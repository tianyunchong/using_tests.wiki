#### 访问地址
https://github.com/kelseyhightower/confd
#### 安装配置
```shell
# ubuntu环境下
### go环境安装
wget https://redirector.gvt1.com/edgedl/go/go1.8.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.8.linux-amd64.tar.gz
su root
cd /home
mkdir gopath
cd gopath
mkdir bin pkg src;

vim ~/.bashrc
新增
# Go environment
export PATH=$PATH:/usr/local/go/bin
export GOPATH=/home/gopath

source ~/.bashrc

go version 

### 安装confd
su root
mkdir -p $GOPATH/src/github.com/kelseyhightower
git clone https://github.com/kelseyhightower/confd.git $GOPATH/src/github.com/kelseyhightower/confd
cd $GOPATH/src/github.com/kelseyhightower/confd
make
mkdir /etc/confd
./bin/confd
```
#### 使用说明
http://xiaorui.cc/2015/01/25/confd%E5%92%8Cetcd%E5%AE%9E%E7%8E%B0%E9%85%8D%E7%BD%AE%E7%AE%A1%E7%90%86%E5%8F%8A%E8%87%AA%E5%8A%A8%E5%8F%91%E7%8E%B0/ 
```shell
#安装etcd,并启动
./etcd
#安装confd,并启动
./bin/confd
# 如何生成配置文件
```