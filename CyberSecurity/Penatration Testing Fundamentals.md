---
tags:
  - offensive
  - cybersecurity
  - ran
  - web
  - dir
  - enterprise
aliases:
  - pen testing
  - red team
---

penatration testing is any activities that involve being hired to get somwhere your not suposed to be digitally of IRL.
# Log descriptions

2026-11-02 offsec 6
2026-11-09 offsec active enumeration -> [[HTB LABS]]
2026-12-06 ending enpoint basics

[[Intermediate Tools]]
## DIR & LOG

```table-of-contents
```

# 6 steps to a pentest 

remember reagardless of any of this crap you can always hire a botfarm and [[DDOS. the lamest way to hack someone]]


1) Enumeration
2) Vunerability assesment 
3) Initial access 
4) Privlage escalation
5) Lateral movement
6) Reporting

## Enumeration 

enumeration just means reconocence. 
- learn about there it systems 
- learn how they run things 
- how they secure serverrooms and cases 
- whats left out
- what webservices and procesess do they use 

### passive enumeration AKA [[OSINT]]
without interacting with the client 
aka whats publically avalible... or through vmwares ESXI service DNSdrumster


SAN is a techniuqe thats used here

tools like nmap and [Nessus](https://www.tenable.com/products/nessus) 

keep in mind rules and scope. this process is cyclical aka its a loop of proceeses sicne they can provide a wide range of results. 
searching for
- subdomains 
- IP adresses 
- usernames
- publicaly avalible sensitive data
gathering this info makes it easier to procede

>[!NOTE]
>Most info gathered at this stage becomes Actionable later



#### WHOIS

tcp service that finds DNS info on a target site

#### Google hacking 

look into search operators for domain fitered searchnig 

you can use logical operators as aswell as file typre specific searching

[complete 44](https://ahrefs.com/blog/google-advanced-search-operators/) 
this is a list of all search operators specifically for googles search engine

mastering this is mastering manual snooping and can help find great info passively 


### Active enumeration 

connecting to the service u wanna screw with.

AD stuff is in here

## vuneraility asssement

very intuative.


## Initial access 

# Enumeration Basics: Host Discovery and Port scanning
2026-11-09

[[NMAP]] will have much more in depth understanding of the main port scanner recon tool see also [[AUTO CHEAT SHEET]] for a list of common ports and there services

skipping this step makes for the easiest overlooking of a lot of useful info 
- os server version 
- services being run 
- open ports...

## nmap defaults and *VERY* basic options

when you run nmap with sudo on a host the host just says up or down and try the First option

### -Pn

forces a scan of all imidiate open common services in the OffSec example the basics are filtered (HTTP And HTTPS) but 22 or SSH is open 

### -sV
system version...

whats it running? Arch BTW??? no its prob ubuntu [[apache]] servers like 80% of the internet... i pulled that number out my tuchas
>[!IMPORTANT]
OpenSSH 8.9p1 Ubuntu 3ubuntu0.7 (Ubuntu Linux; protocol 2.0)

i guess im a good guesser...

[[ports RAN usefull blergs]]

### -sC 

default NSE scripts run Automaticall.

## NSE Scripts 

Nse is usefull for automating both offensive And Defensive analytical Tasks.

some usefull scripts include 
keep in mind the option it may require see [[Nmap-Cheat-Sheet.pdf]] for more info

### --osscanning-guess

also use the **-O** for os Guessing
if -sC doesnt give you the OS info your looking for you can google the system ID it will come up if its listed in the **-sC** scan



> [!Important]
> scanning a range of ips
when you have a few host ips and wanna see how many of them are up and there all the same ip until the end you can scan a range 
 `nmap -sV 192.176.xxx.100-105` scans all ips in the range of those five IP addresses

---
## SpiderFoot

another passive way to automate these tasks is with Spiderfoot just activate it with the command and the option -l

then navigate to https://127.0.0.1:8000

using the passive version makes things run quicker

All option may take up to fifteen minutes+

### by Module 

lets you decide what kind of enumeration you want to do 

like DNS modules or port scanner... etc etc



---


#

# Initial expliot Via Endpoints

great place to start a pentest if you have credentials is an endpoint 

## Whats an Endpoint. 

anything a user can atted to 

- laptops and desktops
- Smartphones and tablets
- Servers
- IoT devices (e.g., smart cameras, sensors)
- Virtual machines and containers
nothing useable w/a screen is safe 
[moriah blackHat](https://youtu.be/5HpphRnlzxk?si=bDGwunVisDHMivtR) she has a cool thing on how IoT's can be explioted using online adds from semi trusted add brokers....


>[!IMPORTANT]
>the only honest marketing Campaine is a dead one


## exploit DB
searching for a service by version and by name on exploitDB which is a exploit site managed by OffSec themselves. 

if an exploit is an Authenticated vuln it means as follows <- 


## using python scripts 

sometimes (never this simple) you can use a python script on a specified version u found on exploit.db
our example uses this 
```bash
python Pyscript_name 192.168.xx.xxx email@evilcorpone.com
```

## [[NetCat]] & Reverse shell

we used a gibbon host vuln setup for us on exploit.db as shown above to get a target machine to trigger a Reverse Shell which was made clear by the NetCat program. netcat deserves its own file entirely since it is integral to the Tcp/Ip stack and talking to machines.

## Expliot frameworks

a place were exploits are descovered developed and made aware of

# Detection Avoidance 

## 'LIVING OFF THE LAND'

LOTL 
as defined by [kaspersky](https://encyclopedia.kaspersky.com/glossary/lotl-living-off-the-land/) defines such attacks as when an attacker uses the resources in house to legitimate its proceses. it deals with detection by becoming a trusted service.

>[!Note]
>Attackers do not leave traces in the form of malicious files on device hard drives, so Living off the Land attacks cannot be detected by comparing [signatures](https://encyclopedia.kaspersky.com/glossary/attack-signature/)

to detect such attacks be aware of Behavioral Analysis. 

### LOTL & microsoft privlage escalation

using SQLCMD on port 1433 or other ports that are avalible that run [sqlcmd](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-use-utility?view=sql-server-ver17) is a simple way to escalate privlages on a windows machine you have access to.

```sql 

EXEC sp_configure 'show advacned options', 1;

```


![[Screenshot_20261130_123546.png]]

this is fig one get thigs set and find your target port using windows shindig
![[escalationsql.png]]

now you can run whoami init lad

# Defense Evasion

we already understand TCP ports and how they work for a firewall ruleset 

something else of note is a technology called [IDS](https://www.paloaltonetworks.com/cyberpedia/what-is-an-intrusion-detection-system-ids) or an IDS is used before the firewall and runs on the network switch device monitoring and notfying admins and defense protocol programs 

an IDS just see's you via behavior either anomaly detection or signiture based for known attack patterns. 

# [[Cloud Penatration]]

computing is going virtual and remote. this trend brings a host of complexity to pen testing.

since you dont own the physical device being tampered it makes thing interesting

cloud pentest follow the same six step process however

## internal enumeration

however lateral movement doesnt matter since its a segmented rented peice of a giant computer farm. therefore you want to re-enumerate the server from within to see private breadcrums in the network to see what you couldnt from the outside. 

## layout and missconfiguration 

CIS gives guidelines on how to properly configure your cloud architucture with your CPS 

![[Screenshot_20261215_121649.png]]


## 1) External enumeration

first thing well check our target domain against common CPS hosters via 

### GOOGLE HACKING

![[Screenshot_20261215_121834.png]]

these are basics however the [[Cloud Computing Big 3]] use these subdomains so besure to cross ref if your target is one of them

![[Big3common.png]]


# Tools links ETC...

## tool

[gray hat warefare](https://grayhatwarfare.com/) 
- a search engine for all things cloud 
- 

john the ripper
- a password cracker that uses a passord.txt file 
- must be comprised via the unshadow tool via 
	- passwd file
	- and etc/shadow/ 
	- for the given users 
[[metasploit]]
- most common youtuber trap for exploit sharing 
- ai recomended by slop channels

[[wireshark]]
- for packet transfer analysis 
- packet sniffing
- pcap analysis in a nice UI format

[DNSDUMPSTER](https://dnsdumpster.com/)

- find public DNS info 

- theHarvester
	- cli tool that scrapes and parses DNSDUMPSTER

[whois](https://www.pentestpad.com/port-exploit/port-43-whois-whois-protocol) 

- tcp 43 lookup service 
- Name server (DNS)
- domain name service


[shodan Search](https://www.shodan.io/) 
- search more in depth... find the ip based location find out alot of fun stuff

https://search.censys.io/
- like shodan but lets you get open port info passively??
- really cool tool imo


https://portswigger.net/burp
- web app analyser 
- paid and free

https://dorksearch.com/
- prebuilt and configured google hackingtool


## more info 

[Pentest life-cycle](https://www.geeksforgeeks.org/penetration-testing-software-engineering/#phases-of-penetration-testing-process) 
- geeks for geeks is still the goat of sites
- ever

[nmap](https://nmap.org/book/) 
- do i need to say more...

[21 Aws privlage escalation methods](https://rhinosecuritylabs.com/aws/aws-privilege-escalation-methods-mitigation/)
- rino labs outlines em 
- IAM methods and mitigation

## glossary 


### cloud reff

Amazon Web Services (AWS):

    amazonaws.com
    cloudfront.net
    elasticbeanstalk.com
    s3.amazonaws.com

Microsoft Azure:

    blob.core.windows.net
    file.core.windows.net
    queue.core.windows.net
    table.core.windows.net
    scm.azurewebsites.net
    p.azurewebsites.net
    azurewebsites.net
    vault.azure.net
    azurewebsites.net
    database.windows.net
    documents.azure.com
    cloudapp.net
    onmicrosoft.com
    azure-api.net
    azureedge.net

Google Cloud Platform (GCP):

    storage.googleapis.com
    firebaseio.com
    appspot.com
    cloudfunctions.net
    firebaseapp.com

IBM Cloud:

    cloud.ibm.com
    mybluemix.net

Oracle Cloud:

    oraclecloud.com

Alibaba Cloud:

    aliyuncs.com

DigitalOcean:

    digitaloceanspaces.com

Heroku:

    herokuapp.com
