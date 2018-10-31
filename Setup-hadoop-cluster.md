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

`192.168.0.1    master`

`192.168.0.2    slave`

`192.168.0.3    slave1`

### Create a new user and group

Before hadoop cluster setup create a new user and a new group in all 3 machines
Let's consider names as below,

group    :- hadoop
username :- hduser
password :- hduser



