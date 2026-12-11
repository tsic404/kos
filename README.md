# KOS

[English](README.en.md)

KOS 是构建在 Kubernetes 上的 homelab 操作系统项目。它为家庭实验室提供一个浏览器桌面，用来管理应用、查看运行状态和维护集群。

本仓库是项目索引，不是发行物：这里不提供安装命令；各组件的取得方式、适用前置和当前能力，请查阅对应仓库已公布的说明，本页不复述这些细节。

## 按角色开始

- **试用者**：安装、引导、升级和状态查询从 [`kosadm`](https://github.com/tsic404/kosadm) 开始；集群与节点要求按该仓已公布的说明确认。浏览器桌面和应用宿主见 [`kos-dashboard`](https://github.com/tsic404/kos-dashboard)，控制面职责与对象边界见 [`kosd`](https://github.com/tsic404/kosd)。
- **扩展作者**：从 [`kos-sdk`](https://github.com/tsic404/kos-sdk) 的清单与打包工具开始；用 [`kos-conformance`](https://github.com/tsic404/kos-conformance) 检查能力、Provider、扩展和应用是否符合契约。
- **源码读者**：按下方项目地图进入对应仓库。平台能力在 `kosd` 与 `kos-node`，桌面和应用宿主在 `kos-dashboard`，各系统应用在各自仓库维护。

## 支持边界

- 各组件的可用状态、限制和维护说明由对应仓库的 README 负责；本页只做导航，不把单个组件的状态外推到整个系统。
- 许可与支持渠道尚未公布；本页不提供许可条款或支持承诺。

## 架构

- **Kubernetes** 负责调度和运行工作负载、服务发现与存储绑定。
- **[`kosd`](https://github.com/tsic404/kosd)** 是 KOS 的控制面。它把工作负载、存储卷和网络入口等资源组织成可管理的对象，提供 API、权限和扩展机制。
- **[`kos-dashboard`](https://github.com/tsic404/kos-dashboard)** 是浏览器桌面。它通过控制面 API 获取数据并托管应用窗口；应用中心、设置等系统应用以扩展包接入 KOS。

## 项目地图

下表列出项目内的仓库及其职责；每个仓库的用法和当前进展见其 README。

| 项目 | 类型 | 职责 | 实现仓 |
|---|---|---|---|
| `kosd` | 平台 | 控制面、对象模型、扩展管理、身份与审计 | [tsic404/kosd](https://github.com/tsic404/kosd) |
| `kos-node` | 平台 | 在每个节点采集并上报设备信息 | [tsic404/kos-node](https://github.com/tsic404/kos-node) |
| `kosadm` | 平台 | 安装、初始化、升级、卸载、救援与状态查询 | [tsic404/kosadm](https://github.com/tsic404/kosadm) |
| `kos-sdk` | 平台 | 扩展和应用开发工具包、清单与打包工具 | [tsic404/kos-sdk](https://github.com/tsic404/kos-sdk) |
| `kos-conformance` | 平台 | 检查能力、Provider、扩展和应用是否符合契约 | [tsic404/kos-conformance](https://github.com/tsic404/kos-conformance) |
| `kos-dashboard` | 桌面 | 浏览器桌面、窗口、dock、应用启动器和应用宿主 | [tsic404/kos-dashboard](https://github.com/tsic404/kos-dashboard) |
| `kos-appstore` | 系统应用 | 应用目录，以及应用安装与升级入口 | [tsic404/kos-appstore](https://github.com/tsic404/kos-appstore) |
| `kos-settings` | 系统应用 | 集群和节点设置、成员与角色、应用可见性、资源用量和维护 | [tsic404/kos-settings](https://github.com/tsic404/kos-settings) |
| `kos-taskmanager` | 系统应用 | 查看应用、Pod 和资源状态，并发起常用应用操作 | [tsic404/kos-taskmanager](https://github.com/tsic404/kos-taskmanager) |
| `kos-storage` | 系统应用 | 查看卷、使用率和备份状态，发起卷迁移 | [tsic404/kos-storage](https://github.com/tsic404/kos-storage) |
| `kos-network` | 系统应用 | 查看网络入口、证书、端口和 DNS 探测结果 | [tsic404/kos-network](https://github.com/tsic404/kos-network) |
| `kos-devicemanager` | 系统应用 | 查看节点硬件、设备和占用情况 | [tsic404/kos-devicemanager](https://github.com/tsic404/kos-devicemanager) |
| `kos-filemanager` | 系统应用 | 浏览获授权卷中的文件，上传或下载文件 | [tsic404/kos-filemanager](https://github.com/tsic404/kos-filemanager) |
| `kos-backup` | 系统应用 | 配置备份策略，发起恢复与演练 | [tsic404/kos-backup](https://github.com/tsic404/kos-backup) |
| `kos-updater` | 系统应用 | 查看版本、组件能力和扩展兼容性 | [tsic404/kos-updater](https://github.com/tsic404/kos-updater) |
| `kos-diagnostics` | 系统应用 | 查看降级原因和阻塞项，导出诊断包 | [tsic404/kos-diagnostics](https://github.com/tsic404/kos-diagnostics) |
| `kos-notification` | 系统应用 | 按订阅向外部渠道发送事件和状态通知 | [tsic404/kos-notification](https://github.com/tsic404/kos-notification) |
| `kos-console` | 系统应用 | 在浏览器中按账号权限打开节点或 Pod 容器的维护终端 | [tsic404/kos-console](https://github.com/tsic404/kos-console) |
