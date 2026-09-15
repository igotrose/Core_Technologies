# Debugging Checklist

## 1. 通用外设不工作

### 1.1 硬件确认

- 供电
- 电平
- 时钟
- 复位
- 连接方向
- 原理图和实际焊接

### 1.2 设备树确认

- `status`
- `compatible`
- `reg`
- `pinctrl`
- GPIO
- clock
- reset
- interrupt
- phy
- power

### 1.3 驱动确认

- defconfig 是否打开
- `.ko` 是否存在
- probe 是否调用
- 是否 deferred probe
- 是否缺依赖

### 1.4 用户态确认

- 设备节点
- 权限
- systemd 服务
- 应用参数
- 网络配置
- Android HAL 配置

### 1.5 验证闭环

- 用最小命令或测试程序证明链路是否正常
- 再回到业务应用

## 2. 常用命令速查

| 方向 | 命令 | 用途 |
|---|---|---|
| 内核日志 | `dmesg -w` | 看 probe、报错、deferred probe、驱动绑定 |
| systemd 日志 | `journalctl -u xxx -b` | 看服务启动失败原因 |
| 模块 | `lsmod` | 查看模块是否加载 |
| 模块信息 | `modinfo xxx.ko` | 查看 vermagic、依赖、描述 |
| 加载模块 | `modprobe xxx` | 按依赖加载模块 |
| 依赖生成 | `depmod -a` | 生成 modules.dep |
| 设备树 | `ls /proc/device-tree` | 查看运行设备树 |
| 反编译运行 DTB | `dtc -I fs -O dts /proc/device-tree -o running.dts` | 确认实际设备树 |
| GPIO | `cat /sys/kernel/debug/gpio` | 查看 GPIO 占用和状态 |
| I2C 总线 | `i2cdetect -l` | 查看 I2C bus |
| I2C 扫描 | `i2cdetect -r -y N` | 扫描设备地址 |
| USB | `lsusb` | 查看 USB 枚举 |
| UDC | `ls /sys/class/udc` | 查看 USB Gadget 控制器 |
| PCIe | `lspci -vvv` | 查看 PCIe 设备和链路 |
| 网络地址 | `ip addr` | 查看 IP |
| 路由 | `ip route` | 查看默认路由 |
| 网口状态 | `ethtool eth0` | 查看 speed、duplex、carrier |
| 抓包 | `tcpdump -i eth0 -n -e` | 看 DHCP、ARP、ICMP |
| Android 日志 | `logcat` | 看 Android 用户态日志 |
| Android 输入 | `getevent` | 看 input 事件 |

## 3. 回答不会的问题

模板：

> 这个点我没有完整负责过，但我会按硬件链路、设备树资源、驱动 probe、用户态验证四层去查。比如先确认供电、时钟、复位，再看 DTS 的 compatible、pinctrl、interrupt 和 clock，然后看 dmesg 是否 probe，最后用最小工具验证设备节点和数据链路。
