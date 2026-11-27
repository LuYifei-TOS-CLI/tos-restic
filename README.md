# restic for TerraMaster TOS

在终端使用 restic 将目录备份到加密仓库，并从快照恢复文件。 上游开发者为 Alexander Neumann and the restic developers，TOS 包由 Lu Yifei 维护。

## 安装与使用

从 [Releases](https://github.com/LuYifei-TOS-CLI/tos-restic/releases) 下载与 TNAS 架构对应的 Deb 和 SHA256SUMS，核对摘要后在 TOS 应用中心手动安装。将示例路径替换为自己的目录。

```sh
restic -r /备份仓库 init
restic -r /备份仓库 backup /要备份的目录
restic -r /备份仓库 snapshots
```

## 隐私与来源

备份内容、目录和文件名将写入你选择的加密仓库。选择远程后端时，restic 会连接该后端传输备份数据。请妥善保管仓库密码。 TOS 安装包使用 [上游项目](https://restic.net) 发布的 Linux 可执行文件，按 soarpkgs 的版本清单校验 SHA-256，随包提供许可证。通过应用中心可卸载命令行工具。
