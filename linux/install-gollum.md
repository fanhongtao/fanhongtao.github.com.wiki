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

为了让 gollum 支持汉语标题（而不是将汉字转换成拼音），还需要安装 `gollum-rugged_adapter` :

```
sudo apt-get install cmake
sudo apt-get install pkg-config
sudo apt-get install libssl-dev
sudo gem install gollum-rugged_adapter
```

启动时还需要指定参数: `--adapter rugged` 才行（已经在 start_wiki.sh 中设置）。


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
