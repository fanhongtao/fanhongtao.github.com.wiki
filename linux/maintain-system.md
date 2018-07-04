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

