# zCore for RISCV components to be developed

## 完善POSIX syscalls
一步步地支持：
* 瑞士军刀BusyBox ;
* 受欢迎的Python ;
* 网络程序，如wpa_supplicant；
* 编译器GCC、LLVM ;
* 机器人控制系统[ROS](https://github.com/ros) ;
<br>

已实现了[常用系统调用](https://github.com/oscomp/testsuits-for-oskernel/blob/main/oscomp_syscalls.md) 列出的大多数；
可参考 [Linux系统调用syscalls的定义](https://man7.org/linux/man-pages/man2/syscalls.2.html) 

## 图形支持：HDMI输出或MIPI-DSI+TP屏幕接口输出
有视频媒体和音频媒体的输出；<br>
可以看高清视频，也可以玩游戏！

zCore for x86_64有基本的[Framebuffer](https://github.com/rcore-os/zCore/blob/9290158e47db3d811dbdf9e2e6dacfa6650c3d0c/kernel-hal-bare/src/arch/x86_64/mod.rs#L230)字符输出

## 支持Fat32文件系统
能从**内置flash**中和从**外置SD**卡中，mount和umount文件系统；
<br>

用于支持裸机操作系统no_std环境的Fat32文件系统的可能用到的Rust库：
[fat32](https://crates.io/crates/fat32) 或 [fatfs](https://crates.io/crates/fatfs)

[Fat32文件系统相关的信息](https://github.com/oscomp/testsuits-for-oskernel/blob/main/fat32-info.md)

## 移植较完备的TCP/IP协议栈

可以参考
[smoltcp](https://github.com/smoltcp-rs/smoltcp)
<br>
[rCore支持的smoltcp](https://github.com/rcore-os/rCore/blob/master/kernel/src/net/test.rs) <br>
目前在x86_64中有cx的可work版；

## 开发网卡驱动
包括有线网和无线WIFI/蓝牙
<br>
有线网络开发中...

Rust网卡驱动参考实现：<br>
- [一个rtl8139网络驱动](https://crates.io/crates/rtl8139-rs)
- [phil-opp的驱动库](https://github.com/phil-opp/drivers)

杰哥大佬之
- [实现e1000驱动](https://jia.je/programming/2019/02/26/network-driver-again/)
- [Qemu virtio-net-device驱动](https://jia.je/programming/2019/01/29/virtio-drivers-implementation/)
- [实现网络的 syscall](https://jia.je/programming/2019/03/04/implement-network-syscalls/)

## 支持外拓GPIO、支持USB外设
开发板连接各种各样的外设

## 适配RISCV开发板
如 平头哥的c906、c910

