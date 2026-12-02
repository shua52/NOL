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
this code is all from the above doc.

```python 
ALPHABET = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
def encrypt(plaintext,key):
ciphertext = ''
for i in range(len(plaintext)):
p = ALPHABET.index(plaintext[i])
k = ALPHABET.index(key[i%len(key)])
c = (p + k) % 26
ciphertext += ALPHABET[c]
return ciphertext

def decrypt(ciphertext,key):
plaintext = ''
for i in range(len(ciphertext)):
p = ALPHABET.index(ciphertext[i])
k = ALPHABET.index(key[i%len(key)])
c = (p - k) % 26
plaintext += ALPHABET[c]
return plaintext
```

what about edge case where key is longer than

### Tetragrams and why we need them.

a tetragram is like a monogram frequency analysis but instead of assuming the alphabet doesnt repeat like a ROT cypher, letters can repeat and stuff. so you can have multi letter collisions therfore making this needed

```python 
import math 

tetrafrequencies = [0]*26^4
for i in range(len(text) - 3):
x = (ALPHABET.index(text[i])*26*26*26 +
ALPHABET.index(text[i+1])*26*26 +
ALPHABET.index(text[i+2])*26 +
ALPHABET.index(text[i+3]))
tetrafrequencies[x] += 1
for i in range(26^4):
tetrafrequencies[i] = tetrafrequencies[i] / (len(text)-3)


```

![[Pasted image 20261202144959.png]]
### takeaways from how to make a vigenere unreadable 

make the cyphertext close to but still magnitudes longer than the cyphertext

use a translator this will rend the output less readable unless known exactly which tanslation program was used. 
	make sure the language you translate to has the most discrepensies 

## XOR binary Cypher 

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

# Fitness

2026-12-02

so when we reffer to Fitness in Cryptographic places (or computer science) we mean to say that its a quantity of how well we fit our desired critieria calculating fitness requires a set of logrithims laid out to determine how close you get to the desired tetragrams (or mono)


## $cos(y_i x_i)$  using vectors to verify Fitness 

aparently facinatingly if you just line the values up into a vector 

```python 
from math import sqrt 
def cosangle(x,y): 
	numerator = 0 lengthx2 = 0 lengthy2 = 0 
	for i in range(len(x)): 
		numerator += x[i]*y[i] 
		lengthx2 += x[i]*x[i] 
		lengthy2 += y[i]*y[i] 
	return numerator / sqrt(lengthx2*lengthy2)
```
i havent verified it works but if you alegedly get a value of -9 or lower its likely corect and then you can run a modified ceaser shift loop.