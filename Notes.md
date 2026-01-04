## Installation of Apache Kafka on ubuntu

### Providing sudo permissions to kafkauser
1. su -
2. sudo usermod -aG sudo kafkauser

### Installing curl and Java
1. sudo apt install curl
2. sudo apt install default-jre


### downloading kafka to Downloads folder
1. curl <download link> -o Downloads/kafka.tgz

### Create a folder kafka
1. mkdir kafka
2. cd kafka


### Unzip files to Kafka folder
1. tar -xvzf ~/Downloads/kafka.tgz --strip 1


### bin will have .sh files for unix OS and inside windows we will have same files with .bat extension for Windows OS

### To start a Kafka server, we need to run script. We can run those scripts multiple times to run multiple brokers on the same machine
### config folder - consists of all configuration settings
### site docs folder - contains documentation

### Installing vcode
1. sudo apt update
2. sudo apt install snapd
3. sudo snap install code --classic


### Inside Kafka folder there is a logs folder. Here Kafka stores server start and stop logs. But inside kafka/config folder, we have a server.properties file. In that file, we have an attribute "log.dirs", which stores Messages sent by producers et cetera.

## Let us see how to start Kafka server.

#### Using below command let us see, if we could start Kafka server:
    __ bin/kafka-server-start.sh config/server.properties __

But it failed because:

    Zookeeper is mandatory in the Kafka cluster and broker will not be started if Zookeeper is unavailable.

So, Kafka could not start without connection to Zookeeper.

### Start Zookeeper

    **bin/Zookeeper-server-start.sh config/zookeeper.properties**

### Start Kafka

    **bin/kafka-server-start.sh config/server.properties**


### Create Topic

    **bin/kafka-topics.sh --create bootstrap-server localhost:9092 --topic names**


### List Topics

    **bin/kafka-topics.sh --list bootstrap-server localhost:9092**


### Describe Topics

    **bin/kafka-topics.sh --describe bootstrap-server localhost:9092--topic names**

    This gives details like 
    
    == Partitions Count - ==
        how many folders created.
    
    == Replication Factor - ==
        This tells how many times each message will be replicated. If we have 3 brokers/ servers in the cluster, we can have replicationfactor set to 3.

    Partition wise details like Topic Name, Replicas, Leader, InSync Replicas

    If we see above, every broken can have multiple partitions. So, for each partition, there will be a leader.









