# 字符设备驱动开发
## 字符设备驱动简介
字符设备是Linux驱动中最基本的一类设备驱动，字符设备就是一个一个字节，按照字节流进行读写操作的设备，读写数据是分先后顺序的   
- **应用程序对驱动层序的调用**
    ![Alt text](<application_call_drivers.png>)
    1. 驱动加载成功后会在`/dev`目录下生成一个响相应的文件，应用程序通过对这个名为`/dev/xxx`的文件进行相应的操作即可实现对硬件的操作，`xxx`是具体的驱动文件名字
    2. 应用程序运行在用户空间，而Linux驱动属于内核的一部分，因此驱动运行于内核空间。所以我们在用户空间想要实现对内核的操作，得使用系统调用
- **Linux驱动的两种运行方式**
    1. 将驱动编译进Linux内核中，这样当Linux内核启动的时候就会自动运行驱动程序
    2. 将驱动编译成模块，Linux下模块扩展名为`.ko`，在Linux内核启动以后使用`modprobe`或者`insmod`命令加载驱动模块
### `file_operations`结构体
```c
struct file_operations {
	struct module *owner;
	loff_t (*llseek) (struct file *, loff_t, int);
	ssize_t (*read) (struct file *, char __user *, size_t, loff_t *);
	ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *);
	ssize_t (*read_iter) (struct kiocb *, struct iov_iter *);
	ssize_t (*write_iter) (struct kiocb *, struct iov_iter *);
	int (*iopoll)(struct kiocb *kiocb, struct io_comp_batch *,
			unsigned int flags);
	int (*iterate_shared) (struct file *, struct dir_context *);
	__poll_t (*poll) (struct file *, struct poll_table_struct *);
	long (*unlocked_ioctl) (struct file *, unsigned int, unsigned long);
	long (*compat_ioctl) (struct file *, unsigned int, unsigned long);
	int (*mmap) (struct file *, struct vm_area_struct *);
	unsigned long mmap_supported_flags;
	int (*open) (struct inode *, struct file *);
	int (*flush) (struct file *, fl_owner_t id);
	int (*release) (struct inode *, struct file *);
	int (*fsync) (struct file *, loff_t, loff_t, int datasync);
	int (*fasync) (int, struct file *, int);
	int (*lock) (struct file *, int, struct file_lock *);
	unsigned long (*get_unmapped_area)(struct file *, unsigned long, unsigned long, unsigned long, unsigned long);
	int (*check_flags)(int);
	int (*flock) (struct file *, int, struct file_lock *);
	ssize_t (*splice_write)(struct pipe_inode_info *, struct file *, loff_t *, size_t, unsigned int);
	ssize_t (*splice_read)(struct file *, loff_t *, struct pipe_inode_info *, size_t, unsigned int);
	void (*splice_eof)(struct file *file);
	int (*setlease)(struct file *, int, struct file_lock **, void **);
	long (*fallocate)(struct file *file, int mode, loff_t offset,
			  loff_t len);
	void (*show_fdinfo)(struct seq_file *m, struct file *f);
#ifndef CONFIG_MMU
	unsigned (*mmap_capabilities)(struct file *);
#endif
	ssize_t (*copy_file_range)(struct file *, loff_t, struct file *,
			loff_t, size_t, unsigned int);
	loff_t (*remap_file_range)(struct file *file_in, loff_t pos_in,
				   struct file *file_out, loff_t pos_out,
				   loff_t len, unsigned int remap_flags);
	int (*fadvise)(struct file *, loff_t, loff_t, int);
	int (*uring_cmd)(struct io_uring_cmd *ioucmd, unsigned int issue_flags);
	int (*uring_cmd_iopoll)(struct io_uring_cmd *, struct io_comp_batch *,
				unsigned int poll_flags);
} __randomize_layout;
```
- `owner`拥有该结构体的模块的指针，一般设置为THIS_MODULE
- `llseek`函数用于修改文件当前的读写位置
- `read`函数用于读取设备文件
- `write`函数用于像设备文件写入发送数据
- `poll`函数用于查询设备是否可以进行非阻塞的读写
- `unlocked_ioctl`函数用于提供对设备的控制，与应用程序中的`ioctl`函数对应
- `mmap`函数用于将设备的内存映射到进程空间中(也就是用户空间)，一般帧缓冲设备会使用此函数
- `open`函数用于打开设备文件
- `release`函数用于释放(关闭)设备文件，与应用程序中的 close 函数对应
- `fasync`函数用于刷新待处理的数据，用于将缓冲区中的数据刷新到磁盘中    


## 字符设备驱动开发步骤
### 驱动模块的加载和卸载
- 模块加载操作    
    ```module_init(xxx_init);```
    `module_init`函数用来向Linux内核注册一个模块加载函数，参数`xxx_init`就是需要注册的具体函数，当使用`modprobe`命令或者`insmod`命令加载驱动的时候，`xxx_init`这个函数就会被调用。
- 模块卸载操作
    ```module_exit(xxx_exit);```
    `module_exit`函数用来向Linux内核注册一个模块卸载函数，参数`xxx_exit`就是需要注册的具体函数，当使用`rmmod`命令卸载具体驱动的时候`xxx_exit`函数就会被调用。
- 字符设备驱动模块加载和卸载函数模板
    ```c
    /* 驱动入口函数 */ 
    static int __init xxx_init(void)
    {
        /* 入口函数具体内容 */ 
        return 0;
    }
    /* 驱动出口函数 */ 
    static void __exit xxx_exit(void)
    {
        /* 出口函数具体内容 */ 
    }
    /* 将上面两个函数指定为驱动的入口和出口函数 */ 
    module_init(xxx_init);
    module_exit(xxx_exit);
    ```
驱动编译完成以后扩展名为`.ko`，可以使用`modprobe`命令或者`insmod`命令加载驱动，
- 假设加载`drv.ko`模块:
    1. ```insmod drv.ko```
        - 该命令不能解决模块的依赖关系，比如`drv.ko`依赖`first.ko`这个模块，就必须先使用`insmod`命令加载`first.ko`这个模块，然后再加载`drv.ko`这个模块
    2. ```modprobe drv.ko```
        - `modprobe`会分析模块的依赖关系，然后会将所有的依赖模块都加载到内核中
- 假设卸载`drv.ko`模块:
    1. ```rmmod drv.ko```
    2. ```modprobe -r drv.ko```
        - `modprobe`命令可以卸载掉驱动模块所依赖的其他模块，前提是这些依赖模块已经没有被其他模块所使用，否则就不能使用`modprobe`来卸载驱动模块
### 字符设备注册与注销
对于字符设备驱动而言，当驱动模块加载成功以后需要注册字符设备，同样，卸载驱动模块的时候也需要注销掉字符设备，其函数原型如下
```c
static inline int register_chrdev(
        unsigned int major,
        const char *name, 
        const struct file_operation *fops);
static inline void unregister_chrdev(
        unsigned int major,
        const char *name);
```
1. `register_chrdev`函数用于注册字符设备
    - `major`，主设备号
    - `name`，设备名字，指向一串字符串
    - `fops`，结构体file_operations 类型指针，指向设备的操作函数集合变量
2. `unregister_chrdev`函数用于注销字符设备
    - `major`，主设备号
    - `name`，设备名字，指向一串字符串
- 字符设备驱动模块加入字符设备注册和注销 
    ```c
    static struct file_operation test_fops;
    /* 驱动入口函数 */ 
    static int __init xxx_init(void)
    {
        /* 入口函数具体内容 */
        int ret_value = 0;
        ret_value = register_chrdev(200, "chrtest", &test_fops);
        if(ret_value < 0)
        {
            /* 字符设备注册失败,自行处理 */ 
        }
        return 0;
    }
    /* 驱动出口函数 */ 
    static void __exit xxx_exit(void)
    {
        /* 注销字符设备驱动 */ 
        unregister_chrdev(200, "chrtest"); 
    }
    /* 将上面两个函数指定为驱动的入口和出口函数 */ 
    module_init(xxx_init);
    module_exit(xxx_exit);
    ```
### 实现设备的具体操作函数
`file_operations`结构体就是设备的具体操作函数，上文中，只是声明了设备，并没有初始化设备，即初始化设备的打开、释放、读写等操作
- 字符设备驱动模块加入加入设备操作函数
    ```c
    /* 打开设备 */
    static int chrtest_open(struct inode* inode, struct file* filp)
    {
        /* 用户实现具体功能 */ 
        return 0;
    }

    /* 从设备读取 */
    static ssize_t chrtest_read(struct file* filp, 
                            char __user* buf, 
                            size_t cnt, 
                            loff_t* offt)
    {
        /* 用户实现具体功能 */ 
        return 0;
    }

    /* 向设备写数据 */ 
    static ssize_t chrtest_write(struct file* filp, 
                            char __user* buf, 
                            size_t cnt, 
                            loff_t* offt)
    {
        /* 用户实现具体功能 */ 
        return 0;
    }

    /* 关闭/释放设备 */ 
    static int chrtest_release(struct inode* inode, struct file* filp)
    {
        /* 用户实现具体功能 */ 
        return 0;
    }

    static struct file_operation test_fops = {
        .owner = THIS_MODULE, 
        .open = chrtest_open, 
        .read = chrtest_read,
        .write = chrtest_write,
        .release = chrtest_release,
    };
    /* 驱动入口函数 */ 
    static int __init xxx_init(void)
    {
        /* 入口函数具体内容 */
        int ret_value = 0;
        ret_value = register_chrdev(200, "chrtest", &test_fops);
        if(ret_value < 0)
        {
            /* 字符设备注册失败,自行处理 */ 
        }
        return 0;
    }
    /* 驱动出口函数 */ 
    static void __exit xxx_exit(void)
    {
        /* 注销字符设备驱动 */ 
        unregister_chrdev(200, "chrtest"); 
    }
    /* 将上面两个函数指定为驱动的入口和出口函数 */ 
    module_init(xxx_init);
    module_exit(xxx_exit);
    ```
### 添加LICENSE和作者信息
LICENSE信息是必须添加的，否则的话编译的时候会报错，作者信息可以添加也可以不添加
```c
MODULE_LICENSE();
MODULE_AUTHOR();
```
- 字符设备驱动模块加入加入LICENSE和作责信息
    ```c
    /* 打开设备 */
    static int chrtest_open(struct inode* inode, struct file* filp)
    {
        /* 用户实现具体功能 */ 
        return 0;
    }

    /* 从设备读取 */
    static ssize_t chrtest_read(struct file* filp, 
                            char __user* buf, 
                            size_t cnt, 
                            loff_t* offt)
    {
        /* 用户实现具体功能 */ 
        return 0;
    }

    /* 向设备写数据 */ 
    static ssize_t chrtest_write(struct file* filp, 
                            char __user* buf, 
                            size_t cnt, 
                            loff_t* offt)
    {
        /* 用户实现具体功能 */ 
        return 0;
    }

    /* 关闭/释放设备 */ 
    static int chrtest_release(struct inode* inode, struct file* filp)
    {
        /* 用户实现具体功能 */ 
        return 0;
    }

    static struct file_operation test_fops = {
        .owner = THIS_MODULE, 
        .open = chrtest_open, 
        .read = chrtest_read,
        .write = chrtest_write,
        .release = chrtest_release,
    };
    /* 驱动入口函数 */ 
    static int __init xxx_init(void)
    {
        /* 入口函数具体内容 */
        int ret_value = 0;
        ret_value = register_chrdev(200, "chrtest", &test_fops);
        if(ret_value < 0)
        {
            /* 字符设备注册失败,自行处理 */ 
        }
        return 0;
    }
    /* 驱动出口函数 */ 
    static void __exit xxx_exit(void)
    {
        /* 注销字符设备驱动 */ 
        unregister_chrdev(200, "chrtest"); 
    }
    /* 将上面两个函数指定为驱动的入口和出口函数 */ 
    module_init(xxx_init);
    module_exit(xxx_exit);
    MODULE_LICENSE("GPL");
    MODULE_AUTHOR("xxx");
    ```

## Linux设备号
### 设备号组成
- Linux中每个设备都有一个设备号，设备号由主设备号和次设备号两部分组成，主设备号表示某一个具体的驱动，次设备号表示使用这个驱动的各个设备，可以使用`cat /proc/devices`查看已经占用的了设备号
- Linux中提供了一个名为`dev_t`的数据类型表示设备号，其类型为`u32`，其中高12位为主设备号，低次设备号
### 设备号的分配
- 静态分配设备号
    驱动开发者可以指定分配一个设备号，前提是这个设备号没被分配过
- 动态分配设备号
    `int alloc_chrdev_region(dev_t *dev, unsigned baseminor, unsigned count, const char *name) `
    - `dev`，保存申请到的设备号
    - `baseminor`，次设备号起始地址
    - `count`，要申请的设备号数量
    - `name`，设备名字    

    `void unregister_chrdev_region(dev_t from, unsigned count) `
    - `from`，要释放的设备号
    - `count`，要释放的设备号数量

## 字符设备驱动实验
在内核中，使用`printk`来输出调试信息，`printk`可以根据日志级别对消息进行分类，一
共有8个消息级别，其中0的优先级最高，7的优先级最低
```c
#define KERN_SOH	"\001"		/* ASCII Start Of Header */
#define KERN_SOH_ASCII	'\001'

#define KERN_EMERG	KERN_SOH "0"	/* system is unusable */
#define KERN_ALERT	KERN_SOH "1"	/* action must be taken immediately */
#define KERN_CRIT	KERN_SOH "2"	/* critical conditions */
#define KERN_ERR	KERN_SOH "3"	/* error conditions */
#define KERN_WARNING	KERN_SOH "4"	/* warning conditions */
#define KERN_NOTICE	KERN_SOH "5"	/* normal but significant condition */
#define KERN_INFO	KERN_SOH "6"	/* informational */
#define KERN_DEBUG	KERN_SOH "7"	/* debug-level messages */
```
1. 完成驱动文件`chrdevbase.c`、`Makefile`和测试应用`chrdevbaseApp.c`的编写
2. 编译程序
    1. 编译`chrdevbase.c`使用`make ARCH=arm64`
    2. 单独编译`chrdevbaseApp.c`需要使用交叉编译工具
    ```aarch64-linux-gnu-gcc -o chrdevbaseApp chrdevbaseApp.c ```
3. 推送驱动模块和测试应用
    ```bash
    adb push chrdevbase.ko /data/local/tmp/
    adb push chrdevbaseApp /data/local/tmp/
    ```
4. 加载驱动模块
     `modprobe chrdevbase.ko`或者`insmod chrdevbase.ko`
    - 可以使用`cat /proc/devices`进行查看是否加载成功
    - 如果使用`modprobe`加载驱动的话可能会出现如下提示
        ![Alt text](modprobe.png)   
        `modprobe`会在`/lib/modules/4.19.232`目录下解析`modules.dep`文件，该文件保存了要加载的`.ko`模块，该文件不需要我们手动创建，可以通过`depmod`命令生成，最后在重新使用`modprobe`加载模块，注意使用这个模块尽量不要加尾缀`.ko`
    - 输入`lsmod`可以查看当前系统中存在的模块
5. 创建设备节点文件
    `mknod /dev/chrdevbase c 200 0 `
    - `/dev/chrdevbase`，表示要创建的节点文件
    - `c`，表示这是一个字符设备
    - `200`，表示主设备号
    - `0`，表示次设备号
    创建完之后可以使用`ls /dev/chrdevbase -l`进行查看
6. `chrdevbase` 设备操作测试
    ```bash
    ./chrdevbaseApp /dev/chrdevbase 1
    ./chrdevbaseApp /dev/chrdevbase 2
    ```
    ![Alt text](chrdevres.png)
7. 卸载驱动模块
    `rmmod chrdevbase`
    - 可以使用`lsmod`查看模块是否存在

**内核日志可以通过`dmesg`查看**

---

## 字符设备与 GPIO 中断高频面试题

## 第一部分：字符设备驱动与文件 I/O

### Q1：`register_chrdev()` 和 `cdev` 接口有什么区别？为什么推荐 `cdev`？

#### `register_chrdev()`

`register_chrdev()` 是较早的字符设备注册接口，将设备号范围和 `file_operations` 一次性注册：

```c
int register_chrdev(unsigned int major,
                    const char *name,
                    const struct file_operations *fops);
```

- `major` 非 0：申请指定主设备号。
- `major` 为 0：动态分配主设备号，成功时返回分配到的主设备号。
- 一个调用会为该主设备号注册一段固定的次设备号范围。
- 接口简单，适合教学和只有一个简单设备的示例。

它的不足是设备号范围与操作集合绑定得比较粗，难以为多个设备实例分别维护独立对象，也不便于精细管理次设备号。

#### `cdev` 接口

现代驱动通常将“设备号申请”和“字符设备对象注册”分开：

```c
dev_t dev_number;
struct cdev cdev;

ret = alloc_chrdev_region(&dev_number, 0, device_count, "demo");
if (ret)
    return ret;

cdev_init(&cdev, &demo_fops);
cdev.owner = THIS_MODULE;

ret = cdev_add(&cdev, dev_number, device_count);
if (ret) {
    unregister_chrdev_region(dev_number, device_count);
    return ret;
}
```

卸载时按照相反顺序释放：

```c
cdev_del(&cdev);
unregister_chrdev_region(dev_number, device_count);
```

#### 为什么更推荐 `cdev`？

- 可以精确指定起始设备号和次设备数量。
- 每个设备实例可以嵌入自己的 `struct cdev`。
- 更容易通过 `container_of()` 找回设备私有结构。
- 便于管理多个次设备和多实例设备。
- 设备号申请、字符设备注册和设备节点创建职责更清晰。
- 更符合 Linux 设备模型的组织方式。

完整工程通常还会创建 class 和 device，使 udev 自动生成设备节点：

```text
alloc_chrdev_region()
        ↓
cdev_init() + cdev_add()
        ↓
class_create()
        ↓
device_create()
        ↓
/dev/demo0
```

需要注意：`cdev_add()` 之后用户就可能访问设备，因此驱动私有数据和同步机制应当先初始化完成。

#### 面试总结

> `register_chrdev()` 是把主设备号和一组文件操作进行粗粒度注册的旧式便捷接口；`cdev` 将设备号分配和字符设备对象注册分开，能够精确管理设备号范围、多实例和设备生命周期，因此实际驱动更推荐使用 `alloc_chrdev_region()`、`cdev_init()`、`cdev_add()` 这一套接口。

### Q2：`copy_to_user()` 和 `copy_from_user()` 能直接用 `memcpy()` 替换吗？为什么？

不能。

`memcpy()` 默认源地址和目标地址都是当前内核可安全访问的普通地址。用户态指针带有 `__user` 标记，可能指向：

- 未映射地址。
- 用户无访问权限的地址。
- 跨越合法和非法页面的区域。
- 在访问过程中触发缺页异常的地址。
- 恶意程序故意传入的非法地址。

如果内核直接使用 `memcpy()` 访问用户指针，无法按照用户访问语义安全处理异常，可能导致内核 oops，甚至形成安全漏洞。

正确写法：

```c
ssize_t demo_write(struct file *file,
                   const char __user *user_buffer,
                   size_t count,
                   loff_t *position)
{
    char kernel_buffer[64];
    size_t copy_size = min(count, sizeof(kernel_buffer));

    if (copy_from_user(kernel_buffer, user_buffer, copy_size))
        return -EFAULT;

    return copy_size;
}
```

```c
ssize_t demo_read(struct file *file,
                  char __user *user_buffer,
                  size_t count,
                  loff_t *position)
{
    const char kernel_buffer[] = "device data\n";
    size_t copy_size = min(count, sizeof(kernel_buffer) - 1);

    if (copy_to_user(user_buffer, kernel_buffer, copy_size))
        return -EFAULT;

    return copy_size;
}
```

特别注意：

> `copy_to_user()` 和 `copy_from_user()` 返回的是未成功复制的字节数，而不是常见的负错误码。返回 0 才表示全部复制成功。

用户内存复制可能发生缺页并睡眠，因此不能在硬中断、软中断、原子上下文或持有自旋锁时调用。

#### 面试总结

> 不能用 `memcpy()` 替换用户内存复制接口。用户指针不可信，可能无效、越权或触发缺页；`copy_to_user()` 和 `copy_from_user()` 使用架构提供的用户访问机制处理权限与异常。它们可能睡眠，所以只能在允许睡眠的上下文调用。

### Q3：系统调用 `open/read/write` 与标准 C 库 `fopen/fread/fwrite` 的根本区别是什么？

#### 系统调用接口

```c
int fd = open(path, O_RDONLY);
ssize_t size = read(fd, buffer, length);
close(fd);
```

- POSIX/操作系统接口。
- 使用整数文件描述符 `fd`。
- 每次 `read()`、`write()` 通常直接请求内核执行 I/O。
- 可以设置 `O_NONBLOCK`、`O_SYNC`、`O_CLOEXEC` 等底层标志。
- 可以配合 `ioctl()`、`poll()`、`mmap()`、`epoll` 使用。

#### 标准 C 库接口

```c
FILE *stream = fopen(path, "r");
size_t count = fread(buffer, 1, length, stream);
fclose(stream);
```

- ISO C 标准库接口。
- 使用 `FILE *` 流对象。
- 通常在用户态维护缓冲区、文件位置、EOF 和错误状态。
- `fread()` 不一定每次都进入内核，可能先从 libc 缓冲区取数据。
- 底层最终通常仍通过 `open/read/write/close` 等系统调用访问 Linux 内核。

调用关系大致为：

```text
fread()
  ↓
libc FILE 缓冲和状态管理
  ↓（需要补充数据时）
read()
  ↓
系统调用进入内核
```

#### 什么时候更适合直接使用系统调用？

- 操作 `/dev` 字符设备并配合 `ioctl()`。
- 需要非阻塞 I/O、`poll/epoll` 或异步事件处理。
- 需要 `mmap()`、文件锁或特殊打开标志。
- 需要精确处理短读、短写、`EINTR` 和内核返回值。
- 不希望受到 stdio 用户态缓冲影响。

普通文本配置文件、格式化输入输出更适合 `fopen/fprintf/fscanf`。设备驱动测试程序通常优先使用 `open/read/write/ioctl/poll/mmap`。

不能对同一个底层文件描述符随意混用 stdio 和系统调用，否则 libc 缓冲位置可能与内核文件位置不同步。

#### 面试总结

> `open/read/write` 是 Linux/POSIX 的低级文件描述符接口，直接对应内核文件操作；`fopen/fread/fwrite` 是 C 标准库的流接口，在用户态增加了缓冲和状态管理，底层通常仍调用系统调用。访问字符设备、使用 `ioctl`、非阻塞 I/O、`poll` 或 `mmap` 时应直接使用系统调用接口。

### Q4：文件描述符 `fd` 在内核中如何与 `struct file` 关联？

`fd` 不是内核指针，而是当前进程文件描述符表中的整数索引。

```text
task_struct
    ↓ files
files_struct
    ↓ fdtable
fd[0] ───────→ struct file
fd[1] ───────→ struct file
fd[3] ───────→ struct file
                    ↓ f_op
             file_operations
                    ↓
          驱动 read/write/ioctl
```

基本流程：

1. `open()` 根据路径找到 inode。
2. 内核创建一次打开实例对应的 `struct file`。
3. 内核在当前进程的 fd table 中找到空槽位。
4. 将该槽位指向 `struct file`，并把槽位编号作为 fd 返回用户态。
5. 后续 `read(fd, ...)` 通过 fd 找到 `struct file`。
6. VFS 通过 `file->f_op->read` 或 `read_iter` 调用文件系统或驱动实现。

需要区分：

- `struct inode`：表示文件系统对象或设备节点，多个打开实例可以共享。
- `struct file`：表示一次打开实例，保存文件位置、标志和 `private_data`。
- `fd`：某个进程 fd table 中的索引。

`dup()` 后不同 fd 可以指向同一个 `struct file`，因此共享文件偏移。`fork()` 后父子进程也可能共享同一个打开文件描述。

字符设备常在 `open()` 中保存私有数据：

```c
static int demo_open(struct inode *inode, struct file *file)
{
    struct demo_device *device;

    device = container_of(inode->i_cdev,
                          struct demo_device,
                          cdev);
    file->private_data = device;
    return 0;
}
```

后续操作直接获取：

```c
struct demo_device *device = file->private_data;
```

#### 面试总结

> fd 是当前进程文件描述符表中的索引，表项指向 `struct file`。系统调用根据 fd 找到 `struct file`，VFS 再通过 `file->f_op` 调用具体文件系统或字符驱动的回调。`struct inode` 表示文件对象，`struct file` 表示一次打开实例。

### Q5：使用 `open()` 读取普通文件的 64 字节标准代码

下面代码处理了 `open()` 失败、信号中断、短读、EOF 和 `close()` 失败：

```c
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int main(int argc, char *argv[])
{
    unsigned char buffer[64];
    size_t total = 0;
    int fd;

    if (argc != 2) {
        fprintf(stderr, "Usage: %s <file>\n", argv[0]);
        return 1;
    }

    fd = open(argv[1], O_RDONLY | O_CLOEXEC);
    if (fd == -1) {
        fprintf(stderr, "open %s failed: %s\n",
                argv[1], strerror(errno));
        return 1;
    }

    while (total < sizeof(buffer)) {
        ssize_t size = read(fd,
                            buffer + total,
                            sizeof(buffer) - total);

        if (size > 0) {
            total += (size_t)size;
            continue;
        }

        if (size == 0) {
            /* EOF：文件不足 64 字节 */
            break;
        }

        if (errno == EINTR) {
            /* 被信号中断，重新读取 */
            continue;
        }

        fprintf(stderr, "read failed: %s\n", strerror(errno));
        close(fd);
        return 1;
    }

    printf("read %zu bytes\n", total);

    if (close(fd) == -1) {
        fprintf(stderr, "close failed: %s\n", strerror(errno));
        return 1;
    }

    return 0;
}
```

为什么使用循环：

- `read()` 返回值可能小于请求长度，这叫短读。
- 普通文件在接近 EOF 时可能不足 64 字节。
- `read()` 可能被信号中断并返回 `-1/EINTR`。
- 单次 `read(fd, buffer, 64)` 不保证一定得到 64 字节。

如果题目只要求“最多读取一次 64 字节”，可以只调用一次 `read()`；如果要求“尽可能读满 64 字节”，就应使用循环。

## 第二部分：GPIO 子系统与中断

### Q6：如何查看一个 GPIO 在内核中的编号？以 `GPIO4_19` 为例

#### 旧式全局 GPIO 编号

一些旧内核和 SoC BSP 使用固定的全局 GPIO 编号：

```text
global_gpio = bank × pins_per_bank + pin_offset
```

如果每个 bank 有 32 个引脚，并且 `GPIO4` 的全局 base 为 `4 × 32`：

```text
GPIO4_19 = 4 × 32 + 19 = 147
```

但是这个公式不是 Linux 通用规则，只有在以下条件成立时才可使用：

- bank 从 0 开始编号。
- 每个 bank 固定 32 个 GPIO。
- gpiochip 的全局 base 与 bank 编号一致。
- BSP 没有动态分配 gpiochip base。

#### 查看运行系统中的映射

旧式 debugfs：

```bash
cat /sys/kernel/debug/gpio
```

可能看到：

```text
gpiochip128: GPIOs 128-159, parent: platform/..., gpio4:
```

此时 `GPIO4_19` 为：

```text
128 + 19 = 147
```

还可以查看 gpiochip：

```bash
ls -l /dev/gpiochip*
gpioinfo
gpioinfo gpiochip4
```

`gpioinfo` 来自 libgpiod 工具集，现代用户态 GPIO 操作应优先使用 `/dev/gpiochipN` 和 line offset，而不是依赖可能变化的全局编号。

#### 设备树中不应手算全局编号

设备树通常使用 phandle、line offset 和 flags：

```dts
reset-gpios = <&gpio4 19 GPIO_ACTIVE_LOW>;
```

这里表达的是：

- GPIO controller：`gpio4`
- controller 内偏移：`19`
- 有效电平：低有效

驱动优先使用 descriptor 接口：

```c
reset_gpio = devm_gpiod_get(dev, "reset", GPIOD_OUT_HIGH);
if (IS_ERR(reset_gpio))
    return PTR_ERR(reset_gpio);
```

#### 面试总结

> 对旧式固定编号 BSP，如果 gpio4 的 base 是 128，则 `GPIO4_19` 的全局编号是 147。但全局编号并不稳定，应该先通过 `/sys/kernel/debug/gpio` 或 `gpioinfo` 确认。设备树和现代驱动应使用 GPIO controller 加 line offset 的 descriptor 模型，不建议手算全局编号。

### Q7：`request_irq()` 的 `dev_id` 有什么作用？为什么 `free_irq()` 必须使用相同指针？

```c
int request_irq(unsigned int irq,
                irq_handler_t handler,
                unsigned long flags,
                const char *name,
                void *dev_id);
```

`dev_id` 有两个主要作用。

#### 1. 作为中断处理函数的私有上下文

```c
static irqreturn_t demo_irq_handler(int irq, void *dev_id)
{
    struct demo_device *device = dev_id;

    /* 使用 device 访问该设备实例的寄存器和状态 */
    return IRQ_HANDLED;
}

ret = request_irq(device->irq,
                  demo_irq_handler,
                  0,
                  "demo",
                  device);
```

同一个中断处理函数可以服务多个设备实例，通过 `dev_id` 区分具体设备，不需要依赖全局变量。

#### 2. 标识共享 IRQ 上的一条 handler 注册

使用 `IRQF_SHARED` 时，一个 IRQ 号上可能注册多个 handler：

```text
IRQ 42
├── handler A, dev_id = device_a
├── handler B, dev_id = device_b
└── handler C, dev_id = device_c
```

`free_irq(irq, dev_id)` 需要同时使用 IRQ 号和 `dev_id` 找到并删除对应注册项：

```c
free_irq(device->irq, device);
```

如果传入不同指针，内核无法确认应该释放共享 IRQ 链表中的哪一个 handler。

共享中断时 `dev_id` 必须是非空且唯一、稳定的指针。每个 handler 还必须读取自己的设备状态寄存器：

- 是本设备产生的中断：处理并返回 `IRQ_HANDLED`。
- 不是本设备产生的中断：返回 `IRQ_NONE`。

使用 `devm_request_irq()` 时，资源通常在设备解绑时自动释放，但 `dev_id` 仍然用于回调上下文和共享中断识别。

#### 面试总结

> `dev_id` 一方面作为中断回调的设备私有数据，另一方面唯一标识该 IRQ 上的一条 handler 注册。共享 IRQ 可能挂有多个 handler，因此 `free_irq()` 必须传入注册时相同的 `dev_id`，才能删除正确的处理函数。

### Q8：中断处理函数中能调用 `copy_to_user()` 吗？为什么？

不能在硬中断处理函数中调用。

原因有两点：

1. `copy_to_user()` 访问用户页面时可能触发缺页并睡眠，而硬中断上下文不能睡眠。
2. 中断发生时的 `current` 只是被中断的进程，不一定是正在等待该设备数据的目标进程，驱动不能随意向它的用户地址写数据。

错误设计：

```c
static irqreturn_t demo_irq_handler(int irq, void *data)
{
    copy_to_user(user_buffer, device_data, size);
    return IRQ_HANDLED;
}
```

正确的数据路径通常是：

```text
硬件产生中断
    ↓
ISR 读取数据或记录状态
    ↓
写入内核环形缓冲区
    ↓
唤醒等待队列
    ↓
用户进程的 read() 被唤醒
    ↓
read 回调在进程上下文调用 copy_to_user()
```

```c
static irqreturn_t demo_irq_handler(int irq, void *data)
{
    struct demo_device *device = data;

    /* 保存数据或完成状态，实际代码需要并发保护 */
    device->data_ready = true;
    wake_up_interruptible(&device->read_queue);
    return IRQ_HANDLED;
}
```

```c
static ssize_t demo_read(struct file *file,
                         char __user *user_buffer,
                         size_t count,
                         loff_t *position)
{
    struct demo_device *device = file->private_data;
    size_t copy_size;
    int ret;

    ret = wait_event_interruptible(device->read_queue,
                                   device->data_ready);
    if (ret)
        return ret;

    copy_size = min(count, device->data_length);
    if (copy_to_user(user_buffer, device->buffer, copy_size))
        return -EFAULT;

    device->data_ready = false;
    return copy_size;
}
```

如果中断后的处理比较复杂，可以使用 threaded IRQ 或 workqueue，但最终访问用户缓冲区通常仍应在对应系统调用的进程上下文完成。

#### 面试总结

> ISR 中不能调用 `copy_to_user()`，因为用户内存访问可能缺页并睡眠，而且中断上下文没有与目标用户缓冲区对应的可靠进程语义。ISR 应把数据保存到内核缓冲区并唤醒等待队列，随后由驱动的 `read()` 在进程上下文中复制给用户。

### Q9：按键驱动为什么需要防抖？如何使用定时器实现？

#### 什么是机械抖动？

机械按键按下或释放时，金属触点不会立即稳定接通或断开，而会在几毫秒内反复跳变：

```text
理想按下：  1 ───────────── 0

实际按下：  1 ──0─1─0──1─0──────── 0
                    抖动区
```

如果 GPIO 每次边沿都触发中断，一次按键动作可能被识别成多次按下和释放。

防抖的核心思想是：

> 检测到边沿后不立即上报，而是等待一段稳定时间；定时结束后重新采样 GPIO，只有状态稳定才上报事件。

#### 定时器防抖流程

```text
GPIO 产生边沿中断
        ↓
重新启动防抖定时器，例如 10~20 ms
        ↓
抖动期间又产生边沿
        ↓
再次把定时器推迟 10~20 ms
        ↓
连续稳定一段时间
        ↓
定时器到期，重新读取 GPIO
        ↓
与上次稳定状态比较
        ↓
状态变化才上报按下/释放事件
```

每次中断都使用 `mod_timer()` 重设到期时间，可以让处理发生在“最后一次抖动之后”。

#### 基于内核 timer 的示例

```c
struct key_device {
    struct gpio_desc *gpio;
    struct timer_list debounce_timer;
    struct input_dev *input;
    unsigned int key_code;
    int stable_state;
};

static void key_debounce_timer(struct timer_list *timer)
{
    struct key_device *key = from_timer(key, timer,
                                        debounce_timer);
    int state;

    state = gpiod_get_value(key->gpio);
    if (state < 0)
        return;

    if (state == key->stable_state)
        return;

    key->stable_state = state;
    input_report_key(key->input, key->key_code, state);
    input_sync(key->input);
}

static irqreturn_t key_irq_handler(int irq, void *dev_id)
{
    struct key_device *key = dev_id;

    mod_timer(&key->debounce_timer,
              jiffies + msecs_to_jiffies(20));
    return IRQ_HANDLED;
}
```

初始化定时器：

```c
timer_setup(&key->debounce_timer, key_debounce_timer, 0);
```

移除驱动时必须同步删除：

```c
del_timer_sync(&key->debounce_timer);
```

否则 timer callback 可能在设备内存释放后继续运行，造成 use-after-free。

#### 为什么示例使用 `gpiod_get_value()`？

普通 timer callback 运行在软中断上下文，不能睡眠。`gpiod_get_value()` 只适用于不会睡眠的 GPIO controller，例如 SoC 内部 MMIO GPIO。

如果 GPIO 来自 I2C/SPI GPIO expander，读取 GPIO 可能需要睡眠，必须改用 delayed work：

```c
static irqreturn_t key_irq_handler(int irq, void *dev_id)
{
    struct key_device *key = dev_id;

    mod_delayed_work(system_wq,
                     &key->debounce_work,
                     msecs_to_jiffies(20));
    return IRQ_HANDLED;
}
```

workqueue 运行在进程上下文，可以使用 `gpiod_get_value_cansleep()`。

#### 还要注意哪些问题？

- 同时配置按下和释放边沿，才能完整上报状态。
- `GPIO_ACTIVE_LOW` 应交给 descriptor API 处理逻辑极性。
- 防抖时间不是越长越好，太长会增加输入延迟。
- 某些 GPIO controller 或按键芯片支持硬件防抖，应优先使用硬件能力。
- 设备树可以使用 `debounce-interval` 描述防抖时间，具体支持取决于绑定和驱动。
- Linux 已有 `gpio-keys` 驱动时，不应重复实现简单 GPIO 按键驱动。
- 中断处理、定时器和驱动移除之间需要正确同步。

#### 面试总结

> 机械按键在状态切换时会产生多次快速边沿。定时器防抖是在第一次边沿后延迟采样，并在后续抖动边沿到来时重新计时；只有 GPIO 连续稳定一段时间后才上报状态。SoC MMIO GPIO 可以在 timer callback 中读取；可能睡眠的 GPIO expander 应使用 delayed work。驱动卸载时必须同步取消 timer 或 work，避免异步回调访问已释放对象。
