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
