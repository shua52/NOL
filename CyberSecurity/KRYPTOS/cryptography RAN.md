#ran #cybersecurity #python #encryption 

2026-10-29 intro and ceaser cyphers 
# Personal Statement

i am unsure what it is exactly about the idea of cryptography maybe the spy kid in me liking secret codes, or the artists within seeking layered meanings.

Regardless of what pulls me to the hidden meanings of cryptography pull me like no other subject in cybersecuritys ever growing surfaces. 

the idea that almost no cyphertext with know methods of encrytion is undercryptable without proper methods is so facinating to me. the idea that no amount of scheduled randomeness cannot be undone is facinating 

## DIR 
```table-of-contents
```
# Man 

## define that john

cryptography a simple word comming from the Greek Prefix Krpytos or **κρυπτός** meaning  hidden, secret, or conceled cryptography takes this idea and uses in in a multiude of mathimatical computaitonal ways... 

## some cool history 
[[WWII non Holocaust]]

the First world war and other global events caused the need for espionage and counter espionage requiring secret codes and encrypted letters and wires. in WWII the ecentric and great [Alan Turing](https://en.wikipedia.org/wiki/Alan_Turing) broke the swiss made encrytion machine engima. an ubreakable wihtout the daily hand delivered cypher. turing cracked the unbreakble code using simple pharses. see above for more.

--- 


# Symetric Encryption

theres alot of symetric encryption techiques.

## Caeser Cypher or <span Style= "color:#8a2100;">ROT</span>

basic as it comes shift the letters by a number n so $$abc ==> GHI$$
this caeser cypher is a $+7$ if the number is above 13 than it can be a negative since going that far is the same as the same number but negative. 

### Pros N Cons simplicity reliablity and general mayhem


it looks off. uniteligable and wrong, its a good first layer or last layer. however its super simple to detect via amount of letter conentration. say E turns to Q (+12) than there the most common letter is q and its prettey simple to see that a word saying EQQ means **see**.

ROT goes from 0-25. ROT(25) makes "A-Za-z"


## Vigenere cypher

vigenere cypher is the first real encrytion techinque. 
it was invented in 16th century
>[!QUOTE]
To encrypt, each letter of the plaintext is shifted by the number of positions indicated by the corresponding letter of the keyword, where 'A' is 0, 'B' is 1, and so on. Decryption reverses this process by shifting the letters back by the same number of positions.

offsec 
[[Five-ways-to-crack-a-Vigenere-cipher.pdf]] 

## XOR binary Cypher 

we start later...

2026-11-01

- imagine a binary key 
- ``110010011100101100011``
- and a plain text 
	- abcdefg....
- using the logic of exlusive or (XOR) chnage or keep letters the same 
read more at [here](https://www.pcmag.com/encyclopedia/term/xor)


# AES: the meat and 'taters

AES is the base for shuffeling your text into a non symetric mess meaning its non reversable without the same Cypher key. this is known as **symetric Key Encryption**


>[!caution]
>AES 64 isnt secure 
>aes typically starts at 128 for insane but goes to 512 for why the heck amount of secure 

# Asymetric encrptyion keys

things that make it imposibel for all sides to know your randomly generated key need a way to verify there creds. enter TLS handshakes.

## SSH 

when using keygen even if your machine is running on local host use the public key. 

someone else might wanna connect.
using public key lets this happen...

## [[SSL n TLS]] and HTTPS

you can encrypt to gpg or gnu's mail based HTTP RSA encrytption thingee


# OWASP encrytion Faliure

this is the No 4 on the [[Web Structures & Attacks#OWASP]] list

