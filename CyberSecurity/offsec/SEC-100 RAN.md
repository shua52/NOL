---
tags:
  - offensive
  - ai
  - cybersecurity
  - dir
  - scripting
  - web
  - microsoft
  - encryption
  - ran
  - build
  - defense
---

# Description
RAN for,  my sec 100 test.
## log 

2026-10-14 - Powershell scrpiting basics.
2026-10-16 - enterprise tech
2026-10-18 - web servers, enterprise firewalls, common ports
2026-10-19 - SIEM and Firewall basics
2026-10-20 - Firewall IPtable syntax
2026-10-27 - firewall Intermediate level. nvm VMs suck 
2026-10-27 - Cloud Computeing fundementals
2026-10-28 - [[AI]]
2026-10-28 - [[cryptography RAN]] baby here we go :)
2026-10-29 - cont
2026-11-01 - XOR cypher and beyond 
2026-11-02 - finished crypto intro -> pentest 
2026-11-03 - DNS Records + passive enumeration
2026-11-09 - cont + nmap Basics Rehash - Web Attacks start
2026-11-10 - SQL intro and OWASP
2026-11-12 - attacking endpoints
2026-11-30 - microsoft & linux basic privelage escalation
2026-12-09 - defense Intro 
2026-12-14 - finished 3 modules 1 defense evasion 2 enpoints 3 intro to defense. 
2026-12-15 - cloud pen testing. [[Penatration Testing Fundamentals|red team]] stuff with AWS AIM



## DIR

```table-of-contents
```
# Networking Info

## DNS

dns converts the plaintext of youtube.com to the Raw IP address that takes you to the local google servers accioated with Youtubes services. 8.8.8.8

- one of the most important internet Techs to this day 

### DNS Record Types
[CloudFlare Learn](https://www.cloudflare.com/learning/dns/dns-records/)

![[Screenshot_20261103_141203.png]]some of the more common DNS record types

#### DNS Key Records

contains the public keys from the site through its history and various subdomains 
- Cert Record holds a list of past Cetificates 
- and past public keys

#### SSHFP 

past ssh public fingerprintings...

# powershell syntax
[powershell Docs](https://learn.microsoft.com/en-us/powershell/) is a great place to start

the main difference visual between powershell's CLI and CMD.exe is the PS at the start of the line.

Poweshell 5.1 is still windows default however newer and open source versions do exist.
## cmdlets

powershell specific idea, lets start with commands 

cmdlets output somethings akin towards Objects as wed find in [[python]] or another object oriented language  

they are known as [.NET or COM](https://learn.microsoft.com/en-us/powershell/scripting/samples/creating-.net-and-com-objects--new-object-?view=powershell-7.4) 

see [[C family]] and **C#**

```powershell
get-help cmd
```
is the same as ``man`` in linux 

### parameters 

if they are denoted by the - char they are a argument. else they are a param

params can tell you stuff about a function or comand the most usefull is ``get-help`` 


square brackets in the ``get-help`` denote a cmdlets optional parameters

#### $system.string
are a type of parameter, that for all intensive puposes functions like any string of text.


 

### Commands 

Accordng to windows

just a file that runs a set of instrcutions from a ``
``.exe`` format these are bulky bec they have to Run an entire bloated file and execute it. 

## Variables and operators 

2026-10-15
### together with CMDLETS

when creating variables in shell and scripts use the ``$`` key to denote it. 
then you can use the entire suite of math operators... not like python but at least you have 
MODULUS ``%`` which  isnt the same as pythons modulus 

> Modulo is an operation (or preposition) that finds the remainder when one number is divided by another. Modulus is a noun that represents the divisor—the number you are dividing by.

thanks bard ai sorry gemini.

### LHS in concatenation

lhs is usefull but not intuitive i have a cyber notebok entry with gemini. [[PS concatenation Gemini]] 

### losely typed 

unlike python PS can be 'Losely Typed' meaning a string that contains only numbers for example can be concatenated into a variable with refular math. see above and ask AI.

``GetType()`` is a method we can add to most anything just to see what wer will be outputing

you can even just change the data type withthe types argument inline say float to int the exact syntax requires ``[int64]`` ``[double]`` etc...
#### integer limits [[Binary, Hex, ASCII, et cetra]]

PS only suports up to 2 bilion bc its not C++ for floats use ``double``


## Methods 
``Contains()`` prob the same as Grep in a way... but it outputs a ``bool`` "True" or "False" 

### -InputObject
is an argument that you guessed it takes user input to a ``$Var`` it outputs in ``syste,.object`` and shows us length 

###  Get-Member 

is a parameter that that finds member object details like name and other objects for a given file.

### -eq 

comparison 

if you just want to see if your numbers even or odd you can 

```powershell 
$num1 = 10
$num2 = $num1 % 2 
```

if its 0 then even else odd 

``-eq`` returns a Booleen aswell ![[Pasted image 20261015104243.png]]
## LOOPIN IT

```powershell 
$var = 1
while($var -ne $max $var++)
{
	write-output $max
	$var--
}
```

this will go forever bc its funny i think....

unless we Ctrl+c and end it :( 

we cookin first try both loop questions we dont talk about how i thought 8 was 9 bec of [[python]]s 0 iteration....

## Functions 

> **Don't hardcode values; use parameters and variables. Don't write unnecessary code even if it doesn't hurt anything. It adds unnecessary complexity. Attention to detail goes a long way when writing any PowerShell code.**
> -- powershell Docs

 ```powershell
 <ApprovedVerb>-<Prefix><SingularNoun>
 ```
 is the format for naming a function

if we want our function to take input as a ``[param]`` thats how you do it see eg: above

## wrap up for RAN 

that was the basics of how everything works remeber to refer to the powershell docs above for any questions, and for more in depth sripts and practice we will use [[PS Scripts]]



---

# Enterprise Networking Fundementals

#enterprise 
SAP and Oracle do somethinig called ERP basically making your networks more efficeint
## atack surface 
1. web portals
2. API's
3. Open Services 
4. Application Forms
5. Any other Points of unauthorised acces like social engineering
6. ShadowIT

### defenders 

must remember anyone can be a threat. the good work bit dan toomey is great...

## Layout of enterprise tech

![[Pasted image 20261016123151.png]]

ask nattanis dad for a ``j*b`` 

### MAYBE split

make sure your liked security isnt liked see dan toomey....


![[Pasted image 20261016123442.png]]

## Small businesses, startups and ai slop...(startups post 2020)

usually operate on 1-2 LAN's and they can be conected via *[[network Segragation.canvas]]* 

### jumpboxes 

- minimal computers that let users connect between LAN zones

### Proxies 

- makes you belive its the destination but only connects you elsewere as a security feature.
- forward proxies connect internal users to external serveices 
- Reverse proxies do the oposite external user to internal service

## routers 

optimised using BGP and OSPF
make stuff run faster and fix subnet issues 

NAT management 

## IPv4 vs NAT 

- they are the same idea, they both adress the internet
	- NAT is just the method of stoping colisons as eveficently as possible
- its just meant to compliment the worst shortcoming of the Widely used IPv4 protocol 

## Storage 
>[!update]
2026-10-19- how they story data


### Direct access storage DAS
they connect to your machine directily or via *Esata*
its all local and was used for backups now that everyrhing is needed everywere cloud and network storage is much more common.

### NAS network attached sotrage 

connected to the net better for sharing to other employees


# Web Servers

common web server Protocols that run HTML include but are not limited to [apache](https://httpd.apache.org/) [nginx](https://nginx.org/) based on java and IIS 

they all fundamentally run on the less secure HTTP which without the S for secure doesn't encrypt and data sent over the web server to/from the client. 

 see also [SSL/TLS certificates] 

the rundowns 

- SSL is older and less used today 
- TLS is the way we decypt data based on User verification. is this user a trusted adult??
	- ok let him in


> [!IMPORTANT]
> these are gross simplification since i deleted my Obsidain file with all the actual notes in it 

[[AUTO CHEAT SHEET]] 

## Data Base servers 

[[Sql General]]

data management they query and produce and configure all your data for the company usernames passwords and company data 

## Mail Servers 

## VM servers 

- a virtualization server hosts a bunch of VM's remotely letting users connect to hosted devices
- it has its own rack of all the required compute needed to run so many machines at once

# Enterprise defenses  
[[Firewall Configuration]]

## Role of Firewall's 

they are both/either hardware and software that defends the users machine from Non trusted adults connection. 

>[!warning]
>are you a insecure connection?
>why dont you take a seat over there
-- Chris hansen

like regular home wifi firewalls everything goes thru the main fella firewall.


you can configure a machine to only allow traffic incoming on one port outgoing on another etc etc. this is especially useful for a server that only need to be doing one thing. aka if its doing something else Huston we have a problem.

### Next Gen firewalls

can sniff the packets themselves to determine if they are what they say they are. and filter the exact outputs. like social media sites being allowed but images deemed inappropriate are filtered .
why you would use company computers for ur IG post i dont want to know? 

> [!story]
> i saw some distinguished lady in Rutgers log into her snap on web on the Rutgers PC thats like a record breaking 5 red flags in one action. lets list them 1)snap web 2) snap at like age 20+ 3) using uni pcs for personal shi 4) snap. 5) im running out of stuff
> 

anyways 

### WEB app firewalls

WAF specifu what can come in and go out of webapp running on specific Servers 


# SIEM And EDR 

## SIEM

[IBM on SIEM](https://www.ibm.com/think/topics/siem) they were originallt log analysis tools that combined both SIM and SEM 
- Info management 
- Security Event management
the term came from garntner in 2005 

SIEM can integrate with third party threat inteligence companys to determine a files status. 

## EDR 

detects what happens and flags the SIEM to say hey some bad happened 


## Rules and tables 

firewalls have 2 kinds of rules 
ingress rule is the inbound ruling 
and egress rulings typically wont drop a connection

# Cloud Computing 

now that companys dont wanna but there own compute they js make amazon host it, 

new attack surface BABY.

## Model de corperate Slop'e

- the cloud provider
	- AWS
	- AZURE 
- the Tenants or the companys 
	- rentout compute and other IT services 

> [!TERM]
> NIST says a model for enabeling a pool of pc reasources to a simplistic kevel thats accesable on demand 

1) storage 
2) Compute Power
3) reasources are *pooled* but you only have access to your companys data 
	1) [How it works](https://www.geeksforgeeks.org/devops/resource-pooling-architecture-in-cloud-computing/) [[Cloud Computing Big 3]] 

there are 3 kinds of service 

1) IaaS 
	1) just the pure raw access to infrastructure
2) PaaS
	1) preintsalled OS and Platform managed 
3) SaaS
	1) service provider made a set of sofware and you js pay to use it.

akizur not usefull until im more advanced :( 

# Cryptography Basics

## encryption

we know what that is... make the data un legible non human readable.

you give plaintext and without the cypher you cant decrypt it.

### Symetric encrytpion 

the definition of Symetric encryption means the same key is used for both encrytion and decryption


# Offensive Intro...

controlled compromising of internal networks...

aka break in within the scope...

## vunerablility test.

- find issues without exploiting
- doesnt always show false posotives
- show but dont use

## [[Penatration Testing Fundamentals]].
- do the bad things 
- see if companysor is exploitable by doing
- the people arent off the table

## [[Web Structures & Attacks]]
- intro to web attacks 
- what are they 
- who 
- how
- attack surface 
- attack vector 
- agentic integration
- buzzwords buzzwords buzzwords

[[wireshark_basics_reference_guide AI]] 

## Privlage escalation

is a large task in a penatration test and is the holy grail of things to do.


doing stuff you dont have permission to do. 

we did this in [[Penatration Testing Fundamentals#LOTL & microsoft privlage escalation]]
with a simple subset of SQL injection into a terminal and found that the sa user had a blank password. so basically an edge case where we made ourselves run commands as a user we normally would not have access to run commands as... again this was dummy simple worth a shot in the wild.

![[Screenshot_20261130_190441.png]]

its always the cute things u gotta be scared of this is linpeas a automated privlage escalation tester.


# Defensive Basics

every Pentester should be able to pass a SOC one at least. to think like an attacker you must be at least in a basic understandment of the defensive fundimentals. to break you must think like a builder. swinging a hammer will only get you so far 

## SOC management






