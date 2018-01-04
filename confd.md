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
[confd和etcd实现配置管理及模板使用](http://xiaorui.cc/2015/01/25/confd%E5%92%8Cetcd%E5%AE%9E%E7%8E%B0%E9%85%8D%E7%BD%AE%E7%AE%A1%E7%90%86%E5%8F%8A%E8%87%AA%E5%8A%A8%E5%8F%91%E7%8E%B0/ )

[Etcd+Confd实现Nginx配置文件自动管理](http://blog.51cto.com/lizhenliang/1910150)

[Confd+etcd实现高可用自动发现](http://www.361way.com/confd-etcd/5470.html)
```shell
#安装etcd,并启动
./etcd
#安装confd,并启动
./bin/confd
# 如何生成配置文件
### 新增配置模板
vim /etc/confd/templates/myconfig.conf.tmpl

[myconfig]
database_url = {{getv "/myapp/database/url"}}
database_user = {{getv "/myapp/database/user"}} 


### 新增配置文件
### keys配置项作用，confd检测的keys，如果改变会重新生成配置文件
vim /etc/confd/conf.d/myconfig.toml

[template]
src = "myconfig.conf.tmpl"                                                                                                                                                                                      
dest = "/tmp/myconfig.conf"
keys = [
    "/myapp/database/url",
    "/myapp/database/user",
]


### cli执行生成下配置文件
### 配置文件为/tmp/myconfig.conf, 根据上面的配置文件
confd -onetime -backend etcd -node http://127.0.0.1:2379
### 时间轮训生成配置文件
confd -interval=60 -backend etcd -node http://127.0.0.1:2379 &
```

#### 配置说明
```shell
conf.d下配置
keys 代表监控节点变动，如果不填，可能会影响到生成配置文件的数据获取, 导致无法获取到内容

#获取/app/dev/test/节点下的节点值，但是注意，如果/app/dev/test/下只是目录节点，什么也不会输出,必须非目录节点
{{range gets "/app/dev/test/*"}}
{{.Value}}
{{end}}

#节点值分割输出
{{range split (getv "/app/dev/test/conf_keys") ":"}}
{{.}}
{{end}}
```

#### 使用感想
##### 好处
1. confd基于etcd,可以实现分布式和强一致性
2. confd可以动态监控etcd中的key值，如果发生变化，动态生成配置文件
3. confd支持多种后端存储consul,zookeeper, mysql, redis等
##### 缺点
1. confd只是动态生成了配置文件，需要配置多个模板和confd配置文件，根据需要生成的配置文件数目
2. confd动态生成配置文件，一台机器应该只能固定位置存放配置文件
3. confd不支持动态建立配置目录，因此一旦配置文件过多，或者需要目录结构组织，除非事先生成好目录结构
4. confd的templates中的[语法](http://blog.csdn.net/ztsinghua/article/details/51643732)还不够强大，无法嵌套使用，因此使用起来不够灵活
##### 总结
能满足预期的需求，但是监控上可能存在短板，只能利用etcd的监控查看key/value配置节点存储，但是confd就不太好监控了，生成配置文件的位置固定，目录无法自动生成，还有confd的模板语法比较简单，无法满足复杂需求，因此配置数据存储上也需要衡量，看怎么存，confd的模板配置可能需要的比较多，当前弄完后，就不需要管了.