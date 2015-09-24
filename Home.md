# Introduction

**Multithreading** is the ability of a program or an operating system process to manage its use by more than one user at a time and to even manage multiple requests by the same user without having to have multiple copies of the programming running in the computer.

The main target of these sessions is to spread some knowledge about techniques and concepts used in multithreaded programming.

This small course will be composed of five practical sessions when we speak about how to improve or solve some issues for a source code written by using new features of c++11.

If you think you do not have enough knowledge to start these sessions, don't worry!, there are millions of pages on internet how speaks about multithreading, you can take a quick look to Simpler [Multithreading in C++0x](http://www.devx.com/SpecialReports/Article/38883)  and [Youtube channel about concurrency](https://www.youtube.com/playlist?list=PL1835A90FC78FF8BE). And remember you should read the book [C++ Concurrency in Action: Practical Multithreading](http://www.cplusplusconcurrencyinaction.com)

After reading and seeing these two pages, perhaps you do not need to do these sessions, but you can come and share your knowledge with all of us.

After these five sessions we hope you will know:

1. Life cycle of threads.
2. Techniques to avoid dead locks.
3. Techniques to synchronize threads efficiently.
4. How to using helgrind and DRD.

# General Linux environment

All source code of these sessions has been developed using ELX (Ericsson distribution of Ubuntu 14.04) on a  quad-core with 8 Gigabytes of memory and running g++ version 4.8 (there is some functionality available since g++ version 4.6 but it is not complete).

you should install package **libboost-all-dev**.

To generate executable files you will use **make** tool. 

You need to install **valgrind** package and tools **helgrind** and **DRD** which will be very useful to study what is happening during our multithread execution.

You could compile the problems and solutions going to its directory and running **Makefile**.

[[First Sesson|Let's suffer one deadlock by not using RAII]]