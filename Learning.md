This is a roadmap for different things you will probably need to know about along the way to decompile and match functions in this project.

# Foundational Knowledge

## C programming
If you're new to programming or have never programmed in a low level language such as C, you will want to learn the basics of that first. There are lots of tutorials on YouTube, [interactive learning material](https://www.learn-c.org/) and books on the topic.

## MIPS assembly
You also want to understand MIPS assembly. If you search around in search engines or on YouTube there are plenty of different learning material.


***

# GCC
Xenogears is compiled using various versions of the GCC that were part of the PSY-Q development kit.

## Compiler optimizations
Xenogears is compiled with the `-O2` flag. This means that the compiler will perform a lot of optimizations. As an overview over some typical compiler optimizations on GCC, see [this page on the decomp.dev wiki](https://wiki.decomp.dev/en/compilers/GCC).


***

# Matching Functions
To our knowledge there's no comprehensive guide to matching current assembly to target assembly. There's probably several reasons for this.

First of all, different compilers tend to have different code generation and behavior. Different compilers can also produce code for different kinds of architecture. In the case of Xenogears we would then need comprehensive guides for the GCC versions the game uses. So, given the lack of that, how do people learn to match functions?

For many, it's probably a lot of pattern matching combined with experience and intuition. You could theoretically reverse engineer the entire GCC binaries to better understand which code it emits under which circumstances, but this is likely to be quite a daunting task. Instead, what we recommend is to dive head first into trying to match functions on decomp.me after learning some fundamental C programming, MIPS assembly and a little about the Playstation 1.

By doing this and asking for help when you get stuck, you will over time see a lot the same patterns or similar situations again and again. Over time, you will then build experience and intuition for it.
