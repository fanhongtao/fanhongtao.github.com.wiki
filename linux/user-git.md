# 创建 git 用户

使用 root 用户执行：

```
useradd -d /home/git -m -s /bin/bash git
passwd git
usermod -a -G sudo git
```

在 git 用户下执行：

```
git config --global user.name "Fan Hongtao"
git config --global user.email "fanhongtao@gmail.com"
git clone https://github.com/fanhongtao/utils.git
ln -s utils/bash_aliases  .bash_aliases
ln -s utils/git-completion.bash  .git-completion.bash
```

# 安装 gitolite

在 git 用户下执行：

```
sudo apt-get install gitolite3
```

参考：[使用 gitolite 管理 git 配置库的权限](http://fanhongtao.github.io/2011/10/10/manage-git-with-gitolite.html)


在 `~/repositories` 目录下执行：

```
ln -s ~/utils/create_repo.sh create_repo.sh
```

修改 Windows 的 `hosts` 文件（在 `C:\Windows\System32\drivers\etc` 目录），增加如下行（需要将 `127.0.0.1` 修改成真实IP）后

```
127.0.0.1   fht.cloudhost
```

常用命令：

```
git clone git@fht.cloudhost:gitolite-admin
git remote add myhost git@fht.cloudhost:fht/...
git push myhost master
```
