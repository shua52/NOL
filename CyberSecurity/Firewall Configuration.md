#cybersecurity #ran 
# Intro and Dir
```table-of-contents
```
there are multiple kinds of firewalls.

on the simplest level a firewall controlls what comes in and out of your network.

> [!IMPORTANT]
> **NETWORK ZONE SECURITY DEPENDS ON A UNIFIED SECURITY IDEAL.**
> make sure your network is secured by the same authrity so its easier to manage and control
> "Each zone should operate under one and only one security policy, and there should be one and only one authority that can set the security policy."
> --offsec
> 


---


## stateless firewalls

operate at the netwrok layer and decide what comes and goes on a tcp ip level they have simple rules that define there behavior 
### ACLs

## Statefull firewalls

keeps track of the state of the happenings. is the computer suposed to be reciving a HTTP requests Right now??

theres a *KEEP ALIVE* header in HTTP packets these firewalls are constantly on the lookout for them 

# NEXT gen firewalls

[this link](https://www.paloaltonetworks.com/network-security/next-generation-firewall) is to paulo alto's site. it basically incorparates proactive security features into your standalone firewall.

these include 
>[!QUOTE]
>threat Prevention (Antivirus, Antispyware, etc)
 URL Filtering
 Decryption Mirroring (Man-in-the-Middle Proxying)
 Global Protect (VPN)
--offsec

cisco had one witha cool name *Firepower*  
# ZONING ARCHITECTURE 

zoning makes your network segmented and harder to mass infect. 

they are zones defined by 

1) the entitys that ocupy the zone
2) entry points
3) network identities 


## micro segmentation

to stop threat actors from moving laterally through a network, if yoy hyper segment your network it makes it much harder to move from network to network. 


# Rules tables & syntax.

were going to discuss the free open source `IPtables` UFW is a [[bash]] ruleset that runs on iptables

## intro
we have all the info come in at the packet header, location destination ip adress contents etc etc 

if the users workstation is the server the port is randomly assigned. or if its in proximity that internet isnt needed.

this is gonna be a need more explanation...

### what is a Firewall rule?

- lanes directing traffic.
- they use the licence plate (sorurce ip address)
- and make/model (the Port)

## IPTables 

to get firewall info use ``IPtables -L``


input/out straight forwards 

forward means it ignores all further filtering

```bash 
ubuntu@mitra:~$ sudo iptables -A INPUT -i eth0 -p tcp -s 192.168.45.241 --dport 22 -j ACCEPT
ubuntu@mitra:~$ sudo iptables -A INPUT -i eth0 -j DROP
ubuntu@mitra:~$ sudo iptables -L --line-numbers
```

this is the input lets see what it does and expain 

-A means Method in
-i means device you connect to the web or firewall with 

>[!Note]
>i use wlan0 on my machine but vmware uses eth0 for its tunneled connection.

-p is either tcp udp or all, what method of internet we using exclusily. 
-j is the closer what causes the connection to drop or to stay connected. 

the seccond line uses no new options 

```shell

Chain INPUT (policy ACCEPT)
num  target     prot opt source               destination         
1    ACCEPT     tcp  --  192.168.45.241       anywhere             tcp dpt:ssh
2    DROP       all  --  anywhere             anywhere            

Chain FORWARD (policy ACCEPT)
num  target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
num  target     prot opt source               destination       
```

since rules are followed by line theres a few things this means 1, dont lock yourself out. 2, break stuff, 3, dont LOCK YOURSELF OUT

> [!IMPORTANT]
> your first rule *MUST BE* one that lets your connection stay up. otherwise you locked yourself out.

use -F to disable rules 

##### rules from file 

to connect a DIR with a iptables function use <

## checking services with nmap 

```bash
sudo nmap -sU -p161 --script=snmp-info 192.168.xx.108
```
checks -port 161 on udp for is it avalible 

sudo nmap -sU 192.168.xx.108 -p161 -P0

to check if the service is up.
