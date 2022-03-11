
## Centos7 

[source digitalocean ](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-firewalld-on-centos-8-fr)

> firewall-cmd --state
Relodd 

 firewall-cmd --reload

Status

> firewall-cmd --list-all

> firewall-cmd --get-default-zone

zone actives

> firewall-cmd --get-active-zones

> firewall-cmd --get-zones

Assign zone for interface 

default zone
> firewall-cmd --set-default-zone=home

> firewall-cmd --zone=home --change-interface=eth0

Services

> firewall-cmd --zone=public --list-services

Add permanent service zone

>firewall-cmd --zone=public --add-service=http --permanent

No good service ( new port)

firewall-cmd --zone=public --add-port=5000/tcp

new Service

> cp /usr/lib/firewalld/services/ssh.xml /etc/firewalld/services/example.xml

>  vi /etc/firewalld/services/example.xml

```
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>SSH</short>
  <description>Secure Shell (SSH) is a protocol for logging into and executing commands on remote machines. It provides secure encrypted communications. If you plan on accessing your machine remotely via SSH over a firewalled interface, enable this option. You need the openssh-server package installed for this option to be useful.</description>
  <port protocol="tcp" port="22"/>
</service>
```
