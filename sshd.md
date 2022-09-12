
# Setup config ssh 

## Avoid force attack
1. vi /etc/hosts.deny


Add the following line to deny all incoming SSH connections to the server:

sshd: ALL

2. vi /etc/hosts.allow

Add an sshd line to allow the IP address of your choice to connect by using public SSH. For example, the following line allows network 172.168.0.21:

sshd: 172.168.0.21

#

## Autolog server without password

> ssh-keygen
 
> ssh-copy-id root@94.23.251.82

> ssh-copy-id root@192.168.1.10
