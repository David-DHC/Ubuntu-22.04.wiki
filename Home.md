# 本机环境
- 操作系统：Ubuntu 20.04.3LTS (Focal Fossa)，64位，系统语言为English (UK)。
- GNOME：3.36.8
- Windowing System：X11

# 科学上网配置（[参考资料](https://zhuanlan.zhihu.com/p/369344633)）：
- 需要注意：由于配置了系统代理，因此只有在科学上网开启时系统才能联网。
1. 下载clash的[官方发行版](https://github.com/Dreamacro/clash/releases)
2. 解压，得到可执行文件，将其命名为clash，并放到一个想放的文件夹里（我放到~/下了）
3. 在这个文件夹里执行`wget -O config.yaml [订阅链接]`进行配置
4. 执行`chmod +x clash`和`ll`两项命令，使clash获得权限
5. 配置系统代理，在Settings-Network-Network Proxy里面选择Manual，将前三个改为127.0.0.1:7890，最后一个改为127.0.0.1:7891
6. 执行`./clash -d .`开启clash，此时应该就可以科学上网了。

# 科学上网的开机自启动
1. 执行`sudo su`进入超级管理员模式，而后`gedit /etc/systemd/system/clash.service`
2. 复制入如下内容，注意把绝对路径（在我电脑上是/home/anduin）改成自己安装clash的绝对路径
```
[Unit]
Description=clash daemon

[Service]
Type=simple
User=root
ExecStart=/home/anduin/clash -d /home/anduin
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
3. 保存并退出编辑。而后执行`systemctl daemon-reload`重新加载daemon，再执行`systemctl enable clash`就完成了自启动配置。
4. 后续可以通过执行`systemctl start/stop/restart/status clash`实现clash的手动开启/手动关闭/手动重启/查看状态。

# 科学上网的配置更新
1. 手动更新：在clash的安装文件夹里重新执行`wget -O config.yaml [订阅链接]`即可
2. 自动更新配置：
    1. 执行`sudo su`进入超级管理员模式
    2. 先执行`export EDITOR=gedit`改变系统默认文件编辑器为自己最喜欢的（我选择了gedit，喜欢nano或者vi的自便），再执行`crontab -e`
    3. 写入如下的内容，注意把绝对路径（在我电脑上是/home/anduin）改成自己安装clash的绝对路径。
```
29 6    * * *   root    pgrep clash | xargs kill -s 9 
30 6    * * *   root    mv /home/anduin/config.yaml /home/anduin/configbackup.yaml 
31 6    * * *   root    wget -P /home/anduin/ -O config.yaml [你的订阅链接]
32 6    * * *   root    nohup /home/anduin/clash -d /opt/clash/
```
3. 保存并退出后，执行`systemctl restart cron`重启cron即可。
# 微信配置：
- 支持：4k屏幕适配、中文显示适配、双开
1. 克隆deepin仓库到本地：`git clone https://github.com/wszqkzqk/deepin-wine-ubuntu.git`
2. 在文件夹中执行`bash install.sh`进行安装
3. 点击此链接[下载deepin-wechat](https://cloud.tsinghua.edu.cn/f/0167fcda320d411dadc3/)
4. 在下载到的文件夹中执行`sudo dpkg -i deepin.com.wechat_2.6.2.31deepin0_i386.deb`以安装微信
# 解决微信4k屏幕适配的方法（[参考资料](https://blog.csdn.net/Hesye/article/details/111087096)）：
    1. 执行`sudo apt-get install winetricks`安装winetricks
    2. 执行`env WINEPREFIX="$HOME/.deepinwine/Deepin-WeChat" /usr/bin/deepin-wine winecfg`打开wine configuration
    3. 在graphics中调节dpi。对于4k屏幕，大概需要调节到240左右。
# 解决微信中文显示适配的办法（[参考资料](https://blog.csdn.net/qq_37624415/article/details/82228572)）：
    1. 下载[simsun.ttc](http://www.pc6.com/softview/SoftView_100415.html)并将其复制到~/.deepinwine/Deepin-WeChat/drive_c/windows/Fonts文件夹下
    2. 新建一个font.reg文件（内容如下）。而后执行`WINEPREFIX=~/.deepinwine/Deepin-WeChat/ deepin-wine regedit ~/Desktop/font.reg`以写入该注册表
```reg
REGEDIT4
[HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\CurrentVersion\FontSubstitutes]
"Arial"="simsun"
"Arial CE,238"="simsun"
"Arial CYR,204"="simsun"
"Arial Greek,161"="simsun"
"Arial TUR,162"="simsun"
"Courier New"="simsun"
"Courier New CE,238"="simsun"
"Courier New CYR,204"="simsun"
"Courier New Greek,161"="simsun"
"Courier New TUR,162"="simsun"
"FixedSys"="simsun"
"Helv"="simsun"
"Helvetica"="simsun"
"MS Sans Serif"="simsun"
"MS Shell Dlg"="simsun"
"MS Shell Dlg 2"="simsun"
"System"="simsun"
"Tahoma"="simsun"
"Times"="simsun"
"Times New Roman CE,238"="simsun"
"Times New Roman CYR,204"="simsun"
"Times New Roman Greek,161"="simsun"
"Times New Roman TUR,162"="simsun"
"Tms Rmn"="simsun"
```

# 微信双开的解决办法（[参考资料](https://blog.csdn.net/qq_38883889/article/details/106398291)）：
    1. 首先确保已经能够正确打开一个微信。
    2. 进入~/.deepinwine目录，复制Deepin-WeChat文件夹到Deepin-WeChat2。
    3. 在终端中执行`sudo su`进入超级管理员模式，分别修改/opt/deepinwine/apps/Deepin-WeChat/run.sh和/opt/deepinwine/tools/run.sh的内容：
```bash
// /opt/deepinwine/apps/Deepin-WeChat/run.sh的原有内容可以全部删除，改为如下内容
BOTTLENAME="Deepin-WeChat"
APPVER="2.6.2.31deepin0"

BOTTLENAME="Deepin-WeChat"
/opt/deepinwine/tools/run.sh $BOTTLENAME $APPVER "$1" "$2" "$3"
BOTTLENAME="Deepin-WeChat2"
/opt/deepinwine/tools/run.sh $BOTTLENAME $APPVER "$1" "$2" "$3"

// 以下是对/opt/deepinwine/tools/run.sh的修改
// CallApp函数内，在Deepin-WeChat一条的后面，添加如下一条代码
"Deepin-WeChat2")
    CallWeChat2 "$1" "$2"
;;

// 在CallWeChat函数后面，添加如下函数
CallWeChat2()
{
    if [ "autostart" == "$1" ]; then
       env WINEPREFIX="$WINEPREFIX" $WINE_CMD /opt/deepinwine/tools/startbottle.exe &
    else
        debug_log "Disable auto update"
        _DeleteRegistry "HKCU\\Software\\Tencent\\WeChat" "UpdateFailCnt"
        _DeleteRegistry "HKCU\\Software\\Tencent\\WeChat" "NeedUpdateType"
        rm "${WINEPREFIX}/drive_c/users/${USER}/Application Data/Tencent/WeChat/All Users/config/configEx.ini"

        export DISABLE_RENDER_CLIPBOARD=1
        export ATTACH_FILE_DIALOG=1
        debug_log "start running..."
        env WINEPREFIX="$WINEPREFIX" $WINE_CMD "c:\\Program Files\\Tencent\\WeChat\\WeChat.exe" &

    fi
}

```