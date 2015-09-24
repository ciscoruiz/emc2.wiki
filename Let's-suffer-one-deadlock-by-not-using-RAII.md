## Statement
RAII is the acronym for [Resource Acquisition Is Initialization](https://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization)

This meant that we must not work with mutex directly, we must lock/unlock then by using any class new C++11 has available as RAII structure. This will assure that any mutex will remain blocked after an unexpected termination of the mutex owner happens.

You should study/compile/run the [source code](https://github.com/ciscoruiz/emc2/blob/master/problems/01_RAII/dirty.cpp) 

The small source code is trying to subtract from an account until there is any money in it. Then something happens.

## Let's start
* Try to understand why/where/when threads start.
* Try to understand what threads are running.
* Try to understand why/where/when threads terminate.
* What would happen without join the thread?

## Solution
Try to change the code in dirty to solve the problem. There is two main ways to solve the problem.

The first way to solve the problem must be very straight forward, but you can read some cons about your possible solution in [Recursive Lock (Mutex) vs Non-Recursive Lock (Mutex)](http://stackoverflow.com/questions/187761/recursive-lock-mutex-vs-non-recursive-lock-mutex).

There is a second way to solve this problem but you should think about a solution based in logical layers. 
