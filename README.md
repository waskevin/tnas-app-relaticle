# Relaticle for TerraMaster TOS

Relaticle  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Relaticle 是一个可在自有 NAS 上运行的容器应用。

- 上游项目：https://relaticle.com
- Docker 镜像：manukminasyan/relaticle:b303d72
- 项目仓库：https://github.com/waskevin/tnas-app-relaticle

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 b303d72，不使用 latest。官方自托管配置需要 PostgreSQL、Redis 和应用容器；本包映射容器 8080 到 TOS 10188，并持久化应用、PostgreSQL 和 Redis 数据。

## Docker 运行示例

```bash
docker compose up -d
```

首次启动后访问 `http://<NAS-IP>:10188`。示例 APP_KEY 和数据库密码仅用于预检，公网部署前必须替换。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Relaticle 上游项目许可证为准。

## 相关链接

- 上游：https://relaticle.com
- 镜像：https://hub.docker.com/r/manukminasyan/relaticle


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
