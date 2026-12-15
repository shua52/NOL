---
aliases:
  - c++
  - cpp
  - c#
  - c notes
tags:
  - C
  - microsoft
  - scripting
  - programing
  - practice
  - ran
---

# Log, Descrition, Index 

## Descrition
this is a all inlusive dump of notes, info, Memes from the extended [C](https://en.wikipedia.org/wiki/C_(programming_language)) family including [C# my baby](https://en.wikipedia.org/wiki/C_Sharp_(programming_language)) and firstoff **C++**
## Log

2026-11-15 -> start 
2026-11-16 -> comilers gcc and code::blocks
2026-11-17 -> variable assingment 

## dir 
```table-of-contents
```

# C++ & Systems Programing

## goal 

[learn C++](https://www.learncpp.com/cpp-tutorial/statements-and-the-structure-of-a-program/) is the site i use 

my current goal is to WITHOUT AI AT ALL create 2 basic In/Out systems programing projects.

1) create a shell meaning 
	1) a custom CLI interface that can understand basic bash functionality including 
	2) cd / ls / pwd / etc...etc
2) create a costom text editer. doesnt need to be neovim js needs to work...
![[C???.jpg]]

## usefull syntax bits 

```cpp
std::cout << sizeof(int) << '\n'; // print how many bytes of memory an int value takes
```

this is usefull if you make something and dont wanna read the archaic tome known as btop 
# C++ RAN
## variables loops etc...

### initilazation vs assignment
initialization gives a variable an initial value at the point when it is created. Assignment gives a variable a value at some point after the variable is created.

## operators and syntax 

``#include``
is the lib importer

>[!TIP]
>It might be helpful to imagine the `<<` operator (and `>>` operator) as a conveyor belt that moves data in the direction indicated. In this case, when the content is conveyed to `std::cout`, it gets output.

to end a line use the ::endl operator or else the results will be concatanated throughout the program.

![[Screenshot_20261207_135519.png]]


### Receving user input editing data

>[!IMPORTANT]
>this will NOT cover memory editing thats more advanced for the scope of these basics

the simplest way to recive data and write it to a variable is

```c++ 
#include <iostream>

int main() {
	std::cout << "whats your favorite number";
	
	int x{};
	std::cin >> x;
	
	std::cout << "crazy guess" << x << n\ std::endl;
	std::cout << "how'd i do?";
	
	return 0;
}
```

### whitespace and formating 

spacing can be interesting

```cpp 
int main()
{
    std::cout << "This is a really, really, really, really, really, really, really, "
        "really long line\n"; // one extra indentation for continuation line

    std::cout << "This is another really, really, really, really, really, really, really, "
                 "really long line\n"; // text aligned with the previous line for continuation line

    std::cout << "This one is short\n";
}
```

The insertion (`<<`) and extraction (`>>`) operators are binary operators, taking `std::cout` or `std::cin` on the left side, and the value to output or variable to input to on the right side. 

### statements // expressions

statments are actions expresions are calculations 
a statement can have an expression in it or it can be without expression. 
3rd ish option is its an expression statment 

## Unintiliased variables & memory storage intro

variable that has not been given a known value (through initialization or assignment) is called an **Uninitialized variable**.  

```cpp
#include <iostream>

int main()
{
    // define an integer variable named x
    int x; // this variable is uninitialized because we haven't given it a value

    // print the value of x to the screen
    std::cout << x << '\n'; // who knows what we'll get, because x is uninitialized

    return 0;
}
```

this is interesting it just assigns x to a random slot of now defunct memory. sometimes you can run this program back to back and get wildly different numbers depending on what your machines runnign at the moment. 

modern compliers are not silly they useally warn you in advance 

```c:\VCprojects\test\test.cpp(11) : warning C4700: uninitialized local variable 'x' used``




