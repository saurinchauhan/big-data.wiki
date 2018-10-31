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
Create a new directory for storing data,

```
cd ~
mkdir data
##
# below are directories we will use in configuring hdfs Name Node, Secondary Name Node,
# Data Node and Mapred directories respectively 
##
mkdir -p /data/nn
mkdir -p /data/snn
mkdir -p /data/dn
mkdir -p /data/mapred/system
mkdir -p /data/mapred/local
```
















