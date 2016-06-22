## 项目搭建

#### IDE配置
* 以Gradle工程方式打开项目
* [Lombok](wiki/lombok) -- IDE配置Lombok支持

#### Redis配置
* docker方式：执行deploy/bin/init_redis.sh
* 手动方式： 创建redis服务，ip：127.0.0.1 port:6379

#### Mysql配置
* docker方式：执行deploy/bin/init_mysql.sh
* 手动方式：创建Mysql服务，ip: 127.0.0.1 port:3306 password:123 
  创建database: user和task