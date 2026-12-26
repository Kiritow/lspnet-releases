# LSPNet 发布

这里发布 LSPNet 节点端程序（Linux，amd64 / arm64）的正式版本。所有版本见 [Releases](https://github.com/Kiritow/lspnet-releases/releases)。

## 安装

需要一台使用 systemd 的 Linux 主机和 root 权限，以及门户中注册节点时得到的令牌。

```sh
# arm64 主机把 amd64 换成 arm64
curl -fL -o lspnetctl https://github.com/Kiritow/lspnet-releases/releases/latest/download/lspnetctl-linux-amd64
chmod +x lspnetctl
sudo ./lspnetctl install
```

安装程序会询问 Controller 地址和节点令牌，下载同版本的 agent 并校验签名，写入 `/etc/lspnet/agent.json`，然后启动 systemd 服务。也可以直接用参数给出，门户在注册节点后会显示完整命令：

```sh
sudo ./lspnetctl install -controller https://controller.example.com -token <令牌>
```

其他节点可以直接访问这台主机时，再加上 `-public <公网 IP 或域名>`，并在防火墙放行 UDP 和 TCP 51820 端口（可用 `-port` 修改）。

安装后用 `sudo lspnetctl status` 查看状态。

## 升级

在门户的节点页面点击升级，或者在节点上运行：

```sh
sudo lspnetctl update v0.2.0
```

新版本无法启动、反复崩溃或连不上 Controller 时会自动回滚到原来的版本。

## 每个版本包含的文件

| 文件 | 说明 |
| --- | --- |
| `lspnetctl-linux-<架构>` | 命令行工具，也是安装程序 |
| `lspnet-core-agent-linux-<架构>.gz` | 节点端服务，由安装程序和自动升级下载 |
| `manifest.json` | 上述文件的大小和 SHA-256 |
| `manifest.json.sig` | `manifest.json` 的 Ed25519 签名 |
| `migrate-agent.sh` | 把早期手工部署的 agent 迁移到 `lspnetctl install` 的安装方式，每台主机只需运行一次 |

安装和升级时会自动校验签名，签名无效的版本不会被安装。发布公钥（Ed25519，base64）：

```
cGmDUl3wnhuiB/Q2iEx91eDXLddx+JkW6YBwreKy4Sk=
```

首次下载的 `lspnetctl` 本身由 HTTPS 保证来源；也可以用 `sha256sum` 与 `manifest.json` 中的值比对。
