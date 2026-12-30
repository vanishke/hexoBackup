---
title: Trivy 微服务镜像漏洞扫描与整改闭环实践
categories:
	- Trivy
tags:
	- Trivy
	- Docker


date: 2026-12-30 09:18:56
---

# 概述

微服务模块上线后，安全扫描机构对线上环境做扫描，一次报出几百条漏洞，要求限期整改。整改动作本身不复杂——升级依赖、重新构建镜像即可；真正卡住的是**改完没法自证**：本地部署的服务没有对应的扫描工具，只能等下个月机构再扫一遍，反馈周期长，中间还会因为某次升级改错而引入新问题。

为此我们对漏洞扫描方案做了调研，最终选用 Trivy：单个二进制、可直接读取镜像层、输出结构化 JSON，配一个 report 插件还能导出 Excel 与 Markdown。基于它把流程固化为「扫描 → 定位 → 改依赖 → 复扫对比」，每一轮整改都能拿出前后数字。

# Trivy 简介

Trivy 是 Aqua Security 开源的漏洞扫描器，Apache-2.0 协议，可扫描容器镜像、文件系统、代码仓库与 Kubernetes 等多种目标，社区活跃、版本迭代频繁。它不依赖 Docker 守护进程，直接解析镜像层，因此在内网离线机器上也能独立运行。

| 特点 | 对我们的意义 |
| --- | --- |
| 单二进制分发 | Go 静态编译，拷一个文件就能跑，Ubuntu 22.04 与 CentOS 7.7 通用，glibc 版本不受限 |
| 直接读镜像层 | 不需要先把容器跑起来，扫的就是即将上线的那份产物 |
| OS 包与语言依赖统一扫 | 系统包和 jar 里的三方库出现在同一份报告里，不用再装第二套工具 |
| 输出结构化 JSON | 组件、版本、修复版本都在字段里，便于脚本加工、留档和前后对比 |
| 每条漏洞带修复版本 | 整改时直接知道该升到哪个版本，不用逐个查公告 |
| 开源免费、插件可扩展 | 官方插件机制即可挂上 report 插件，导出 Excel 与 Markdown 满足汇报需求 |

# 环境示例

| 项 | 说明 |
| --- | --- |
| 操作系统 | Ubuntu 22.04.5 LTS（jammy）、CentOS 7.7.1908 |
| 扫描机 | `10.20.35.88` |
| 镜像仓库 | `harbor.demo-lab.net:8443` |
| 示例镜像 | `demo/api-service:20261230` |

# 环境要求

| 项 | 要求 |
| --- | --- |
| Trivy | 0.77.0，单二进制，无额外运行时依赖 |
| 插件 | `trivy-plugin-report`，用于导出 xlsx / md |
| 网络 | 能访问 `ghcr.io` 拉取漏洞库；离线环境需预置缓存 |
| 权限 | 能拉取私有仓库镜像，`docker login` 或提供 `config.json` |

> 漏洞库首次下载约 150 MB，Java 库更大。内网出口慢的机器，宁可先手动 `--download-db-only`，也别让扫描卡在超时上。

# 核心步骤

## 获取安装包

官方每个版本都会同时给出多发行版、多架构的包，安装前先按环境挑对应文件，不要照抄别人的文件名。

| 资源 | 地址 |
| --- | --- |
| Trivy 0.77.0 发布页 | [github.com/aquasecurity/trivy/releases/tag/v0.77.0](https://github.com/aquasecurity/trivy/releases/tag/v0.77.0) |
| report 插件仓库 | [github.com/miao2sec/trivy-plugin-report](https://github.com/miao2sec/trivy-plugin-report/tree/main) |

包名规则固定为 `trivy_<版本>_<系统>-<架构>.<扩展名>`，发布页同时提供 `checksums.txt` 用于校验：

| 目标环境 | 文件名 |
| --- | --- |
| Ubuntu 22.04 / x86_64 | `trivy_0.77.0_Linux-64bit.deb` |
| CentOS 7.7 / x86_64 | `trivy_0.77.0_Linux-64bit.rpm` |
| 任意发行版 / x86_64 | `trivy_0.77.0_Linux-64bit.tar.gz` |
| ARM64 服务器 | `trivy_0.77.0_Linux-ARM64.tar.gz` |

## 安装 Trivy：Ubuntu 在线

官方维护了 apt 源，升级方便，适合能出网的构建机。

```bash
sudo apt-get install wget gnupg
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install trivy
```

Ubuntu 22.04 的发行代号是 `jammy`，`lsb_release -sc` 会直接取到，不用手写。装完 `trivy --version` 能看到版本即说明源配对了。

## 安装 Trivy：CentOS 在线

```bash
cat << EOF | sudo tee -a /etc/yum.repos.d/trivy.repo
[trivy]
name=Trivy repository
baseurl=https://aquasecurity.github.io/trivy-repo/rpm/releases/\$basearch/
gpgcheck=1
enabled=1
gpgkey=https://aquasecurity.github.io/trivy-repo/rpm/public.key
EOF
sudo yum -y update
sudo yum -y install trivy
```

CentOS 7.7 这套环境要注意两点。一是系统已于 2024 年停止维护，自带 `base`/`updates` 源多数已失效，`yum install` 会先因为读不到旧源元数据而失败——此时不要纠缠修源，直接走下面的 rpm 或 tar.gz。二是 Trivy 是 Go 静态编译的单个二进制，CentOS 7 的 glibc 2.17 不影响运行，这一点比很多依赖动态库的扫描器省心。

## 安装 Trivy：离线环境

离线的做法只有一条主线：在能出网的机器上取安装包，拷进去装。两种发行版分别用 deb 和 rpm。

```bash
# 有网的机器先下载（以 x86_64 为例，ARM64 把 Linux-64bit 换成 Linux-ARM64）
BASE=https://github.com/aquasecurity/trivy/releases/download/v0.77.0
wget $BASE/trivy_0.77.0_Linux-64bit.deb
wget $BASE/trivy_0.77.0_Linux-64bit.rpm
wget $BASE/trivy_0.77.0_Linux-64bit.tar.gz
wget $BASE/checksums.txt

# 校验完整性，确认无误再往内网拷
sha256sum -c checksums.txt --ignore-missing

# Ubuntu 22.04
sudo dpkg -i trivy_0.77.0_Linux-64bit.deb

# CentOS 7.7
sudo rpm -ivh trivy_0.77.0_Linux-64bit.rpm

# 通用兜底：任何发行版都能用，不碰包管理器
tar -xzf trivy_0.77.0_Linux-64bit.tar.gz
sudo install -m 755 trivy /usr/local/bin/trivy
```

| 方式 | 适用 | 说明 |
| --- | --- | --- |
| `dpkg -i` | Ubuntu / Debian | 无依赖，缺依赖时报错可改用 tar.gz |
| `rpm -ivh` | CentOS / RHEL | 同上，`--nodeps` 仅在确认无依赖时使用 |
| tar.gz | 任意 | 只放一个二进制，升级靠覆盖，最不容易出岔子 |

离线环境真正棘手的是漏洞库。可以在有网机器上把缓存拉全，再整体拷过去：

```bash
# 有网机器：只下库不扫描
trivy image --download-db-only --cache-dir /data/trivy-cache
trivy image --download-java-db-only --cache-dir /data/trivy-cache

# 打包 /data/trivy-cache，拷到离线机同一路径后，扫描时跳过更新
trivy image --skip-db-update --skip-java-db-update --cache-dir /data/trivy-cache demo/api-service:20261230
```

| 参数 | 含义 |
| --- | --- |
| `--cache-dir` | 漏洞库与扫描缓存目录，离线复用时必须显式指定 |
| `--skip-db-update` | 只读本地库，不去连 ghcr.io |
| `--skip-java-db-update` | Java 库同样跳过，两个参数要成对出现 |

> 缓存会过期（默认 12 小时）。离线机 `/data/trivy-cache` 拷完记得 `touch` 一下元数据文件，或把系统时间对齐，否则会被判定为过期而尝试联网。

## 安装 report 插件

在线一条命令：

```bash
trivy plugin install github.com/miao2sec/trivy-plugin-report
trivy plugin list
```

离线时 `trivy plugin install` 会按 `plugin.yaml` 里的 `uri` 去 GitHub 下载二进制，自然失败。可行的做法是先把插件解包，把 `uri` 改成本地包路径，再重新打包安装。

```bash
# 1. 解包官方压缩包（版本与架构按实际发布文件取，amd64 对应包名 _linux-amd64）
mkdir -p /root/trivy-report-plugin
tar -xzf /root/trivy-plugin-report_0.3.3_linux-amd64.tar.gz -C /root/trivy-report-plugin

# 2. 确认解出来的结构，plugin.yaml 必须在本层
find /root/trivy-report-plugin -maxdepth 3 -type f -ls

# 3. 看一下原始的 plugin.yaml
cat /root/trivy-report-plugin/plugin.yaml
```

原始 `plugin.yaml` 长这样，`platforms` 里写的是远程下载地址，`bin` 指向包内可执行文件：

```yaml
platforms:
  - selector:
      os: linux
      arch: amd64
    uri: https://github.com/miao2sec/trivy-plugin-report/releases/download/v0.3.3/trivy-plugin-report_0.3.3_linux-amd64.tar.gz
    bin: ./report
```

把 `uri` 换成刚拷进内网的本地包路径，其余字段不动：

```yaml
platforms:
  - selector:
      os: linux
      arch: amd64
    uri: /root/trivy-plugin-report_0.3.3_linux-amd64.tar.gz
    bin: ./report
```

改完在解包目录内重新打包，再用本地包安装：

```bash
cd /root/trivy-report-plugin
tar -czf /root/trivy-plugin-report-local.tar.gz .

trivy plugin install /root/trivy-plugin-report-local.tar.gz
trivy plugin list
```

| 要点 | 说明 |
| --- | --- |
| 打包用 `.` | 必须在解包目录内打包，`plugin.yaml` 要落在包根；多套一层目录会让 Trivy 找不到清单 |
| 架构要对 | `arch` 与目标机一致才生效，源码包名里的 `amd64`/`arm64` 也要对得上 |
| 发行版无关 | 插件是静态编译的二进制，Ubuntu 22.04 与 CentOS 7.7 的装法完全一致，没有 deb/rpm 之分 |
| 路径写绝对 | `trivy plugin install` 传的是本地包路径，写成相对路径会因工作目录不同而失败 |
| 用户隔离 | 装在哪个用户下就只对谁生效，`sudo` 走的是 `/root/.trivy/plugins/` |

## 扫描单个镜像

```bash
trivy image \
  --scanners vuln \
  --timeout 30m \
  --db-repository ghcr.io/aquasecurity/trivy-db:2 \
  --java-db-repository ghcr.io/aquasecurity/trivy-java-db:1 \
  -f json -o out/api-service.json \
  harbor.demo-lab.net:8443/demo/api-service:20261230
```

| 参数 | 含义 |
| --- | --- |
| `--scanners vuln` | 只扫漏洞，跳过 secret 与 config，速度快一半以上 |
| `--timeout 30m` | 首扫要拉库，默认超时容易中断 |
| `-f json -o` | 落盘而非打印，后续转换和复核都基于这份文件 |

扫描私有仓库前先确认凭证可用，否则报 `unauthorized`。凭据可以来自 `docker login`，也可以挂载 `config.json` 到 `DOCKER_CONFIG` 指定目录，后者更适合流水线。

## 导出 Excel

```bash
trivy report --excel-file out/api-service_20261230.xlsx --beautify < out/api-service.json
```

表格按严重级别分组，Critical 与 High 会带背景色，适合直接发给非技术同事或贴进评审材料。

## 导出 Markdown

```bash
trivy report --markdown-file out/api-service_20261230.md --beautify < out/api-service.json
```

Markdown 保留漏洞描述与参考链接，适合归档进工单，或随版本记录一起提交。

插件从标准输入读取 JSON，所以两条命令都用重定向喂文件，比再扫一遍镜像省时间。`--beautify` 只影响排版，不加以长文本会把单元格撑到无法阅读。

装好插件、扫出 JSON、导出表格，剩下的就是按归属逐轮改版本，再用新 tag 复扫把数字对上。

# 参考

| 资源 | 地址 |
| --- | --- |
| Trivy 官方文档 | [trivy.dev/docs/latest/guide](https://trivy.dev/docs/latest/guide/) |
| Trivy 项目仓库 | [github.com/aquasecurity/trivy](https://github.com/aquasecurity/trivy) |
| Trivy 0.77.0 发布页 | [github.com/aquasecurity/trivy/releases/tag/v0.77.0](https://github.com/aquasecurity/trivy/releases/tag/v0.77.0) |
| trivy-plugin-report 项目仓库 | [github.com/miao2sec/trivy-plugin-report](https://github.com/miao2sec/trivy-plugin-report/tree/main) |
| trivy-plugin-report 发布页 | [github.com/miao2sec/trivy-plugin-report/releases](https://github.com/miao2sec/trivy-plugin-report/releases) |
