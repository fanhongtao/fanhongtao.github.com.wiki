# 初始

修改 /etc/host， 增加如下行：

```
127.0.0.1	fht-host
```

增加本行是因为我将主机命名为 `fht-host`，需要根据实际名字进行修改。

# 升级 Ubuntu

解决登录时提示有软件包可以更新的问题，

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
sudo reboot
```

---

多次升级后， `/boot` 目录下会有很多 image 文件

```
dpkg --get-selections|grep linux-image
sudo apt-get purge linux-image-extra-4.4.0-62-generic 
sudo apt-get autoremove
```

其中， purge 后需要填写 grep 出来状态为 “deinstall” 的 image ，可能会有多个。

# 升级 Ubuntu 大版本

当有新的大版本可以升级时，系统会给出类似如下提示（可以从 '16.04.5 LTS' 升级到 '18.04.1 LTS'）：

```
Welcome to Ubuntu 16.04.5 LTS (GNU/Linux 4.4.0-130-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

12 packages can be updated.
7 updates are security updates.

New release '18.04.1 LTS' available.
Run 'do-release-upgrade' to upgrade to it.
```

这时，如果通过 ssh 登录方式（远程）运行

```
sudo do-release-upgrade
```

运行过程中，ssh登录会被断开。过一会重新通过 ssh 连接上服务器，却又看不到升级相关的界面了。

此时，可以通过 `screen` 命令重新 Attach 到升级界面上去。

```
git@fht-host:~$ sudo screen -list
[sudo] password for git: 
There is a screen on:
	20188.ubuntu-release-upgrade-screen-window	(10/20/2018 02:41:44 PM)	(Detached)
1 Socket in /run/screen/S-root.
git@fht-host:~$ sudo screen -d -r 20188.ubuntu-release-upgrade-screen-window
```

