# Gladys for TerraMaster TOS

Gladys 是面向 TerraMaster TOS 的自托管家庭自动化 Web 应用说明与部署文档。

## 应用简介

Gladys Assistant 提供家庭自动化设备管理、场景和集成能力；本配置提供其 Web 服务与 SQLite 数据持久化。

- 上游项目：https://gladysassistant.com/
- Docker 镜像：gladysassistant/gladys:sha-7ce82ef
- 项目仓库：https://github.com/waskevin/tnas-app-gladys

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 sha-7ce82ef，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

Web 界面映射到 NAS 宿主端口 `10620`（容器端口 `80`）。如需改端口，只修改左侧宿主端口，不要修改容器端口。

## 配置与数据

- SQLite 数据库位于容器 `/var/lib/gladysassistant`，由 `./data` 持久化到 NAS。
- `SERVER_PORT` 保持为容器内部端口 `80`；时区可通过 `TZ` 调整。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged、host network 或 Docker socket；硬件集成需按上游文档另行评估。
- 许可证：以 Gladys 上游项目许可证为准。

## 相关链接

- 上游：https://gladysassistant.com/
- 镜像：https://hub.docker.com/r/gladysassistant/gladys

## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。

