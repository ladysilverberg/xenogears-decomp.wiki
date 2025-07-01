# Welcome
Welcome to the xenogears-decomp wiki!
We try to keep all our information about the project and how you can contribute here.

## Where to find us?
Most of the communication happens on [Discord](https://discord.gg/tch8h5Vw8E) in the **#xenogears** channel.

## How do I get started?
If you're entirely new to this, the amount of things you need to learn and do can be quite overwhelming. Take it one step at a time, and don't hesitate to ask for help on discord if you get stuck.

First of all, follow the [build instructions](https://github.com/ladysilverberg/xenogears-decomp/tree/main?tab=readme-ov-file#building). Once you have a matching build, you can have a look at [how you can match your first function](https://github.com/ladysilverberg/xenogears-decomp/wiki/Getting-started).


***
# Contributing
There are several ways you can contribute to this project. If you're interested in helping with one or several of these things, please let us know on Discord and we will do our best to get you up to speed.

### Reverse engineering
Xenogears does not contain any debug symbols. In order to make matching easier, we can lay a good foundation by doing static and dynamic analysis to recover data structures and understand what functions do and name them. We can also understand how global data is used and define symbols for those as well.

This work is typically done in [Ghidra](https://github.com/NationalSecurityAgency/ghidra) for static analysis. We can also use a debugger in an emulator such as [Duckstation](https://www.duckstation.org/) to dynamically step through code and inspect memory as well.

### Matching functions
This is the process of taking the disassembled instructions of a function and turning it into C-code which compiles down to *the exact same* assembly code. We can never be certain that this C-code is identical to what the developers originally wrote, but we can be certain that it is semantically equivalent. In other words, doing this will give us a reference implementation in C which we will be certain works in exactly the same way as the original C-code.

This work involves using finding from reverse engineering and working together on platforms such as [decomp.me](https://decomp.me/) to match different functions.

### Automation and tooling
There's generally always something which can be done better when it comes to our tooling and automation. Contributing to this usually involves writing or improving exists scripts, tools and pipelines. Some examples of things you can help with are:

* Ghidra scripts for importing symbol names, data structures and function signatures from splat.
* Decompilers for various high level scripting languages used by the game
* Scripts which automatically creates context to be used on decomp.me

### Documentation and resources
There's usually always something which has not been written down in the wiki here yet, or which can be improved on.
