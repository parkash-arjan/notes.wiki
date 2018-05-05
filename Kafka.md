Commands to start Apache Kafka on windows



### Start Zoo-Keeper

.\bin\windows\zookeeper-server-start.bat   .\config\zookeeper.properties

## Start kafka

.\bin\windows\kafka-server-start.bat   .\config\server.properties

### Create Kafka Topic
.\bin\windows\kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic first-kafka-topic


### Producer to send message to Topic
.\bin\windows\kafka-console-producer.bat --broker-list localhost:9092 --topic first-kafka-topic Hello Kafka Topic



### Consumer to consume message
.\bin\windows\kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic first-kafka-topic  --from-beginning

### Run Multi broker kafka On Windows
.\bin\windows\kafka-server-start.bat .\config\server0.properties 
.\bin\windows\kafka-server-start.bat .\config\server1.properties
.\bin\windows\kafka-server-start.bat .\config\server2.properties




### List Topics
.\bin\windows\kafka-topics.bat --list --zookeeper localhost:2181