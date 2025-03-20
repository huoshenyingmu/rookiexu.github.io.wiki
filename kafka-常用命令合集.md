### 重建topic
1、备份topic元数据\
./bin/kafka-topics.sh --zookeeper localhost:2181 --describe --topic [topic-name] </br>

Topic: [topic-name]	PartitionCount: 3	ReplicationFactor: 3	Configs: retention.ms=604800000\n

2、删除
./bin/kafka-topics.sh --zookeeper localhost:2181 --delete --topic [topic-name]\n
3、根据元数据，创建topic
./bin/kafka-topics.sh --zookeeper localhost:2181 --create --topic [topic-name]--partitions 3 --replication-factor 3 --config retention.ms=604800000
### 删除消费组
./bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --delete --group [消费组名称]