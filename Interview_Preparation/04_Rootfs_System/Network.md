# Network Interview

## 1. netplan / NetworkManager / systemd-networkd 区别

`netplan`：配置生成层，后端可以是 NetworkManager 或 systemd-networkd。

`NetworkManager`：适合 WiFi、热点、动态网络、桌面/复杂网络。

`systemd-networkd`：适合固定网络、嵌入式简单网络、服务端网络。

## 2. DHCP 成功但不能上网怎么查？

```bash
ip addr
ip route
cat /etc/resolv.conf
ping <gateway>
ping 8.8.8.8
ping www.baidu.com
tcpdump -i <iface> -n
```

判断：

- 能 ping 网关：二层基本 OK
- 能 ping 公网 IP：路由 OK
- 不能解析域名：DNS 问题
- DHCP 没拿到 IP：抓 DHCP 包

## 3. 4G / 5G 模组网络排查

常用命令：

```bash
lsusb
dmesg -w
ip link
ls /dev/cdc-wdm*
ls /dev/ttyUSB*
systemctl status quectel-*.service
journalctl -u quectel-*.service -b
```

排查层次：

1. USB 是否枚举
2. 驱动是否绑定，如 `qmi_wwan` / `cdc_ncm`
3. 控制口是否存在，如 `/dev/cdc-wdm0` / `/dev/ttyUSB2`
4. SIM、信号、注册状态是否正常
5. DHCP、默认路由、DNS 是否正确

## 4. tcpdump 怎么用？

抓 DHCP：

```bash
tcpdump -i eth0 -n -e port 67 or port 68
```

抓 ARP / ICMP：

```bash
tcpdump -i eth0 -n -e arp or icmp
```

抓某个主机：

```bash
tcpdump -i eth0 host <ip>
```
