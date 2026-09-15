# systemd Interview

## 1. systemd 服务怎么排查？

先看状态：

```bash
systemctl status xxx.service
```

再看日志：

```bash
journalctl -u xxx.service -b
journalctl -u xxx.service -b -f
```

## 2. 常见失败原因

- `ExecStart` 路径不对
- 脚本没有执行权限
- 工作目录不对
- 环境变量缺失
- 依赖顺序不对
- 需要网络但网络未 ready
- 服务类型 `simple` / `oneshot` / `forking` 选错

## 3. 需要网络的服务怎么写？

常见依赖：

```ini
[Unit]
Wants=network-online.target
After=network-online.target
```

如果只是基础网络服务已启动，不一定代表已经拿到 IP。需要确认是否启用了对应的 wait-online 服务。

## 4. oneshot 和 simple 区别？

`simple`：进程启动后持续运行，systemd 认为主进程就是服务。

`oneshot`：执行一次命令后退出，适合初始化脚本。常配合：

```ini
RemainAfterExit=yes
```
