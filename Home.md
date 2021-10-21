# 本机环境
- 操作系统：Ubuntu 20.04.3LTS (Focal Fossa)，64位，系统语言为English (UK)。
- Gnome：3.36.8
- Windowing System：X11

# Gnome extension的手动安装（[参考资料](https://blog.csdn.net/u014175785/article/details/111059396)）
1. 进入[Gnome Extension](https://extensions.gnome.org/)官网，先选择本机Gnome版本，再下载匹配本版本Gnome的最新版本extension的zip。
2. 解压，点开其中的metadata.json，复制`uuid`的值，并将extension文件夹的名称改为这个值。
3. 把改好名字的文件夹复制到~/.local/share/gnome-shell/extensions/中
4. `Alt+F2`打开`Run a command`界面，输入字母`r`之后按回车以重启Gnome，如此便安装成功。

# nvidia显卡配置（[参考资料](https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-20-04-focal-fossa-linux)）
1. 执行`ubuntu-drivers devices`查看本机所需要的nvidia driver类型
```
== /sys/devices/pci0000:00/0000:00:01.0/0000:01:00.0 ==
modalias : pci:v000010DEd00001F95sv000017AAsd00003F95bc03sc00i00
vendor   : NVIDIA Corporation
driver   : nvidia-driver-460-server - distro non-free
driver   : nvidia-driver-450-server - distro non-free
driver   : nvidia-driver-460 - distro non-free
driver   : nvidia-driver-470 - distro non-free recommended
driver   : nvidia-driver-470-server - distro non-free
driver   : xserver-xorg-video-nouveau - distro free builtin
```
2. 上面列出的driver里面，批注`recommended`的就是我们要安装的。`sudo apt-get install nvidia-driver-470`即可。
3. 在NVIDIA X Server Settings里面，找到PRIME Profiles选项卡，选中NVIDIA(Performance Mode)。
4. 重启。重启前应当确保拔掉显示器的hdmi线，直到系统完成启动并顺利进入GUI界面后再插上。

# 双显示器条件下，每个显示器使用不同的桌面壁纸
1. 计算好每个显示器的大小，然后把两张桌面壁纸拼在一起，注意像素
2. `sudo apt-get install nitrogen`下载nitrogen
3. 在右下角Preferences里选中拼好的壁纸所在的文件夹，而后选中壁纸
4. 把左下角的Automatic模式改为Zoomed Fill模式，点击右下角的apply，完成。