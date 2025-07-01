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