# Rootfs Interview

## 1. Rootfs 移植核心是什么？

Rootfs 移植核心是让用户态、内核模块、驱动、服务和镜像打包匹配。

重点内容：

- 架构和 libc 匹配
- `/lib/modules/$(uname -r)`
- firmware
- udev
- systemd
- 网络
- 挂载
- 权限
- 启动脚本
- 软件源
- deb 包
- overlay

## 2. `/lib/modules/$(uname -r)` 为什么重要？

内核模块加载依赖当前运行内核版本。外部驱动要放到：

```bash
/lib/modules/$(uname -r)/
```

然后执行：

```bash
depmod -a
modprobe <module>
```

否则 `modprobe` 可能找不到模块或依赖。

## 3. linux headers 作用？

第三方外部模块编译需要和当前运行内核一致的：

- Kbuild
- 内核配置
- Module.symvers
- 头文件
- 符号版本信息

headers 不匹配时可能编译失败，或者能编译但符号版本不一致，导致 `insmod` / `modprobe` 失败。

## 4. Rootfs 客制化常见内容

- 替换软件源
- 预装 deb 包
- 放入驱动模块
- 放入 firmware
- 添加 systemd 服务
- 配置网络
- 配置自动挂载
- 添加客户初始化脚本
- 修改 SSH、Web、HDMI UI 等服务
- 打包烧录镜像
