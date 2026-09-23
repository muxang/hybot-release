# hybot-release

hybot（币安 U 本位合约 bot）的**升级产物仓库**：仅存放编译好的二进制、SHA256 校验文件与安装脚本。
无源码、无任何密钥或账户配置。

## 安装默认实例

脚本会使用 sudo 安装 systemd 服务。推荐先下载再运行，以便 sudo 在终端请求密码：

```bash
curl -fsSL https://raw.githubusercontent.com/muxang/hybot-release/main/install.sh -o hybot-install.sh
bash hybot-install.sh
```

默认实例安装到 `~/hybot`，服务名为 `hybot.service`，默认面板端口为 `8788`。已有安装继续使用原来的
目录、配置、数据库和服务，重复执行以上命令即更新到最新版。

若使用 root，或当前用户已配置免密 sudo，也可以直接执行：

```bash
curl -fsSL https://raw.githubusercontent.com/muxang/hybot-release/main/install.sh | bash
```

首次安装会生成随机管理密码，显示在安装结果中，并写入实例 `.env` 的 `DASH_PASS`。

## 同一服务器安装多个客户端

每个新增客户端使用唯一实例名和独立面板端口：

```bash
curl -fsSL https://raw.githubusercontent.com/muxang/hybot-release/main/install.sh -o hybot-install.sh
bash hybot-install.sh --instance account-b --port 8789
bash hybot-install.sh --instance account-c --port 8790
```

以 `account-b` 为例：

- 安装目录：`~/hybot-account-b`
- systemd 服务：`hybot-account-b.service`
- 面板端口：`8789`
- `.env`、SQLite 数据库、日志、二进制和在线升级均与其他实例隔离

实例名只能包含字母、数字、下划线和短横线，长度为 1–32 个字符。首次创建命名实例必须指定端口；
脚本会检查已有实例配置和系统监听端口，发现冲突会停止安装。

## 更新、查看和回滚指定实例

```bash
# 更新命名实例（沿用已有端口和配置）
bash hybot-install.sh --instance account-b

# 查看运行状态和日志
systemctl status hybot-account-b
journalctl -u hybot-account-b -f

# 回滚该实例的上一个二进制
bash hybot-install.sh --instance account-b --rollback
```

默认实例回滚仍使用：

```bash
bash hybot-install.sh --rollback
```

已有实例的端口应在对应实例的管理面板中修改，不能在更新时重新传 `--port`，避免 SQLite 中保存的配置
覆盖 `.env`。每个实例需要分别配置面板密码、币安 API 和 CoinMarketCap API。

每个实例会独立执行在线升级：下载并校验 SHA256、替换本实例二进制、退出后由对应 systemd 服务重新拉起，
不会重启或覆盖同一服务器上的其他实例。

## 只安装不启动

```bash
bash hybot-install.sh --instance account-b --port 8789 --no-start
```

配置完成后启动：

```bash
sudo systemctl start hybot-account-b
```
