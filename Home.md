# 本机环境
- 操作系统：Ubuntu 20.04.3LTS (Focal Fossa)，64位，系统语言为English (UK)。
- Gnome：3.36.8
- Windowing System：X11

# Gnome extension的手动安装（[参考资料](https://blog.csdn.net/u014175785/article/details/111059396)）
1. 进入[Gnome Extension](https://extensions.gnome.org/)官网，先选择本机Gnome版本，再下载匹配本版本Gnome的最新版本extension的zip。
2. 解压，点开其中的metadata.json，复制`uuid`的值，并将extension文件夹的名称改为这个值。
3. 把改好名字的文件夹复制到~/.local/share/gnome-shell/extensions/中
4. `Alt+F2`打开`Run a command`界面，输入字母`r`之后按回车以重启Gnome，如此便安装成功。