### 配置使用etcd
```shell
#ubuntu配置安装
curl -L  https://github.com/coreos/etcd/releases/download/v2.3.0-alpha.1/etcd-v2.3.0-alpha.1-linux-amd64.tar.gz -o etcd-v2.3.0-alpha.1-linux-amd64.tar.gz
tar xzvf etcd-v2.3.0-alpha.1-linux-amd64.tar.gz
./etcd

#配置环境变量
vim ~/.bashrc
export ETCD=/usr/local/etcd
export PATH=$PATH:$ETCD

# 集群配置etcd
https://www.cnblogs.com/opama/p/5836674.html
```

### 使用etcdctl
```shell
etcdctl get /app/test/tst
```