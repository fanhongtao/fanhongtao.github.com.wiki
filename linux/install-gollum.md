# 安装 gollum

```
sudo apt-get install ruby
sudo apt-get install ruby-dev
sudo apt-get install make build-essential
sudo apt-get install libicu-dev
sudo apt-get install zlib1g-dev  # libz-dev
sudo gem install gollum
gem install github-markdown
```

倒数第二行 `sudo gem install gollum` 才是安装 gollum，前面的都是添加编译 gollum 时的依赖库。
最后一行是为了使用 github 的 markdown 格式，如：表格

在 `$HOME` 下执行：

```
ln -s ~/utils/start_wiki.sh .
```

# 创建Wiki

在 `$HOME` 下执行

```
mkdir wiki
cd wiki
git clone https://github.com/fanhongtao/fanhongtao.github.com.wiki.git
mv fanhongtao.github.com.wiki/ study
mkdir temp
cd temp
git init
```

# 启动 Wiki

```
~/start_wiki.sh  ~/wiki/study
~/start_wiki.sh  ~/wiki/temp  4568
```
