## Statement

We have bad news, you do not need more than one thread and one Mutex to generate a deadlock, as you can see you can generate it with only one thread and only one mutex which is being misused.

The good news is that this pattern of failure is easy to detect and it should be easy to solve.

You should study/compile/run the [source code](https://github.com/ciscoruiz/emc2/blob/master/problems/02_auto_deadlock/dirty.cpp):
>cd problems/02_auto_deadlock<br/>
>make<br/>
>./dirty<br/> 


## Let's start
* Try to understand why/where/when threads start.
* Try to understand what threads are running.
* Try to understand why/where/when threads terminate.
* What would happen without join the thread?
* Try to think about how it is possible an only one thread locks itself.

## Solution
The first way to solve the problem must be very straight forward, but you can read some cons about your possible solution in [Recursive Lock (Mutex) vs Non-Recursive Lock (Mutex)](http://stackoverflow.com/questions/187761/recursive-lock-mutex-vs-non-recursive-lock-mutex).

There is a second way to solve this problem but you should think about a solution based in logical layers. 

Try to change the code in dirty to solve the problem. There is two main ways to solve the problem. [[Suggested Solutions|Solution Logical Layers]].

