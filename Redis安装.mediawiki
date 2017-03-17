编译方式
下载源码
wget http://download.redis.io/releases/redis-2.8.3.tar.gz
解压文件
tar xzf redis-2.8.3.tar.gz
编译
cd redis-2.8.3
make
编译完成后，src生成有四个可执行文件redis-server、redis-benchmark、redis-cli和redis.conf
将其拷贝到
mkdir /usr/redis
启动服务
redis-server redis.conf
进入客户端
redis-cli
