This wiki explains setup of hadoop multi node cluster, with 1 master node and 2 slave nodes

### Prerequisites:

1. ubuntu
1. ssh
1. java 8
1. hadoop-2.8.5

### Consider we have below set of machines
* master :- 192.168.0.1
* slave  :- 192.168.0.2
* slave1 :- 192.168.0.3

### Update /etc/hosts file with hostname of above IP
Add below lines in all 3 machines

```
192.168.0.1    master
192.168.0.2    slave
192.168.0.3    slave1
```

### Create a new user and group

Before hadoop cluster setup create a new user and a new group in all 3 machines

Let's consider names as below,
```
group    :- hadoop
username :- hduser
password :- hduser
```
Below are the commands to add above user and group,
```
# add a group
sudo addgroup hadoop

# add new user under 'hadoop' group
sudo adduser --ingroup hadoop hduser

#  make user as root
add above user in sudoers
sudo usermod -aG sudo hduser
```

### You will require to disable IPv6
For that edit `/etc/sysctl.conf`, and append below lines to disable ipv6

```
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```

### After above changes let's setup ssh access for the cluster
Login to master node with 'hduser'
Generate an ssh key without password in 'master' node
```
# generate ssh key with default name id_rsa
ssh-keygen -t rsa -P ""

# copy newly generated key in 'authorized_keys'
cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys
```
After generating ssh key in master node, add this public key in all slave node's authorized_keys file

```
# copy ssh key in slave node
ssh-copy-id -i $HOME/.ssh/id_rsa.pub hduser@slave

# copy ssh key in slave1 node
ssh-copy-id -i $HOME/.ssh/id_rsa.pub hduser@slave1
```

**With above changes done your machines are ready with basic configuration for hadoop setup**

***

Let's start setting up hadoop...

Download hadoop binary from its releases page,
[https://hadoop.apache.org/releases.html](https://hadoop.apache.org/releases.html)

I have used version 2.8.5 for this setup.
After downloading binary file 'hadoop-2.8.5.tar.gz'
Extract it in hduser home directory,

```
tar -xzvf hadoop-2.8.5.tar.gz
# rename hadoop-2.8.5 directory to hadoop
mv hadoop-2.8.5 hadoop

```

### Add hadoop environment variables
```
##	Add hadoop environment variables in .bashrc
echo "### HADOOP Variables ###" >> ~/.bashrc
echo "export HADOOP_HOME=~/hadoop" >> ~/.bashrc
echo "export HADOOP_INSTALL=\$HADOOP_HOME" >> ~/.bashrc
echo "export HADOOP_MAPRED_HOME=\$HADOOP_HOME" >> ~/.bashrc
echo "export HADOOP_COMMON_HOME=\$HADOOP_HOME" >> ~/.bashrc
echo "export HADOOP_HDFS_HOME=\$HADOOP_HOME" >> ~/.bashrc
echo "export YARN_HOME=\$HADOOP_HOME" >> ~/.bashrc
echo "export HADOOP_COMMON_LIB_NATIVE_DIR=\$HADOOP_HOME/lib/native" >> ~/.bashrc
echo "export PATH=\$PATH:\$HADOOP_HOME/sbin:\$HADOOP_HOME/bin" >> ~/.bashrc
```

### Add JAVA_HOME in .bashrc if not added already

```
##	Add JAVA_HOME in .bashrc
echo "### JAVA HOME ###" >> ~/.bashrc
echo "export JAVA_HOME=/usr/lib/jvm/java-8-oracle/" >> ~/.bashrc
echo "export PATH=\$PATH:\$JAVA_HOME/bin" >> ~/.bashrc
```

After above changes hit below command to load these variables,

```
source ~/.bashrc
```

### Create a new directory for storing data,

```
cd ~
mkdir data
##
# Below are directories we will use in configuring hdfs Name Node, Secondary Name Node,
# Data Node and Mapred directories respectively 
##
mkdir -p /data/nn
mkdir -p /data/snn
mkdir -p /data/dn
mkdir -p /data/mapred/system
mkdir -p /data/mapred/local
```

For basic configuration I have made changes in 4 xml files in, `~/hadoop/etc/hadoop/` directory

1. core-site.xml
1. hdfs-site.xml
1. yarn-site.xml
1. mapred-site.xml

These files have been added in code section, please refer there for details [(xml Location)](https://github.com/saurinchauhan/big-data/tree/master/setup-hadoop)

You can directly copy above xml files into your setup. This configuration is enough for starting the cluster.

Before starting format NameNode on master

`hadoop namenode -format`

### Start HDFS

Goto `~/hadoop/sbin` in master 

And to start HDFS, run `./start-dfs.sh` script

It will start Name Node on master and Data Node on master,slave and slave1 nodes.

You can verify if nodes have started or not with `jps` command.
It will display result like below
```
15603 NameNode
30794 Jps
16045 SecondaryNameNode
15805 DataNode
```
NameNode web UI is available on 50070 port by default.

You can view UI on,
`http://master:50070`

### Start YARN

Goto `~/hadoop/sbin` in master 

And to start YARN, run `./start-yarn.sh` script

It will start NodeManager in all 3 machines master, slave and slave1.
You can verify the same with `jps` command.

In my configuration I have setup YARN UI on 8088 port so you can verify the UI with below URL
`http://master:8088/cluster`


### Stop HDFS and YARN
To stop HDFS and YARN use `./stop-dfs.sh` and `./stop-yarn.sh` respectively.








