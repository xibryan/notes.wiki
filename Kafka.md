# 一、 Kafka是什么

# 二、 有哪些特性

# 三、 使用

## 1. 命令工具
1. 查看所有的topic

kafka-topics.sh --list -zookeeper 10.247.7.126:24002,10.247.7.107:24002,10.247.7.29:24002/kafka

2. 查看topic中的数据

kafka-console-consumer.sh --bootstrap-server 10.247.7.107:21007,10.247.7.126:21007,10.247.7.29:21007 --topic ODAEDATASET._DEFAULT.tbl_space_stream._DEFAULT --group test --from-beginning --consumer.config Kafka/kafka/config/producer.properties


## 2. api接口

# 四、 架构

# 五、源码