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
### 单机启动
```shell
nohup ./etcd  --data-dir ./data.etcd/  --listen-client-urls http://172.20.12.100:2379,http://127.0.0.1:2379 --advertise-client-urls http://172.20.10.109:2379 & >./log/etcd.log
```

### 集群配置
```shell
./etcd --name infra0 --initial-advertise-peer-urls http://192.168.8.165:2380 \
  --listen-peer-urls http://0.0.0.0:2380 \
  --listen-client-urls http://0.0.0.0:2379,http://0.0.0.0:4001 \
  --advertise-client-urls http://192.168.8.165:2379 \
  --initial-cluster-token etcd-cluster-1 \
  --initial-cluster infra0=http://192.168.8.165:2380,infra1=http://192.168.8.152:2380 \
  --initial-cluster-state new


etcd --name  infra0    --listen-peer-urls  http://0.0.0.0:2380  --listen-client-urls  http://192.168.8.165:2379,http://127.0.0.1:2379  --advertise-client-urls  http://192.168.8.165:2379


  ./etcd --name infra1 --initial-advertise-peer-urls http://192.168.8.152:2380 \
  --listen-peer-urls http://0.0.0.0:2380 \
  --listen-client-urls http://0.0.0.0:2379,http://0.0.0.0:4001 \
  --advertise-client-urls http://192.168.8.152:2379 \
  --initial-cluster-token etcd-cluster-1 \
  --initial-cluster infra0=http://192.168.8.165:2380,infra1=http://192.168.8.152:2380 \
  --initial-cluster-state new

  etcd --name  infra0    --listen-peer-urls  http://0.0.0.0:2380  --listen-client-urls  http://192.168.8.152:2379,http://127.0.0.1:2379  --advertise-client-urls  http://192.168.8.152:2379
```