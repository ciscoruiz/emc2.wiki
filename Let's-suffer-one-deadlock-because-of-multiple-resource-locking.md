# Statement
One of the most difficult deadlock to solve is when your code needs to lock simultaneously two or more different resources. Once you lock two resources in no matter what order you always must follow that order, in other case sooner or later all your threads will become locked.

Suppose resources R1 and R2, and threads T1 and T2 which are running some different tasks and they are acting upon R1 and R2.

To do its task T1 locks R1 and then locks R2. To do its task T2 locks R2 and then locks R1. It starts with R1 and R2 in a release state.

Then T1 reserves R1 and then CPU scheduler gets it out. Then T2 starts to run and reserves R2 and then CPU scheduler gets it out. T1 tries to start but it is waiting for R2, it will get out of CPU, then T2 tries to start but it is waiting for R1 ... and so on. 

None of them will ever terminate, none of them will ever release its critical sections.

***

In the worst case scenario, you could have sixty threads running in a _good_ way, they are locking theirs mutex in a _correct_ order (for example, first locks R2 and then locks R1, then releases R1 and then releases R2). But at some point a new functionality starts to lock in a _bad_ way (works over R1 and then R2), then all your threads will become locked in some (short) space of time.

## Let's start
We are going to describe this kind of problem on a “real” situation. Let’s imagine we need to implement a message broker who maintains a list of resources. In time to time these resources become unavailable and they will need some additional action to recover theirs functionality.

When one resource becomes unavailable it will be annotated in the list of the agent who is responsible to recover its functionality, and it will be removed from the list of resources to use.

You should study/compile/run the [source code](https://github.com/ciscoruiz/emc2/tree/master/problems/03_nested_resources) 

There will be some threads running in parallel using resources by using the class [ResourceBroker](https://github.com/ciscoruiz/emc2/blob/master/problems/03_nested_resources/ResourceBroker.hpp). This class will make a round-robin delivery over available resources.

If one resource becomes unavailable then it will be managed by [ResourceBroker](https://github.com/ciscoruiz/emc2/blob/master/problems/03_nested_resources/ResourceBroker.hpp) until it will be available again.

[ResourceBroker](https://github.com/ciscoruiz/emc2/blob/master/problems/03_nested_resources/ResourceBroker.hpp) maintains the list of resources to be used and the list of resources to be recovered.

There will be a lot of threads running the next function:

> [void brokerMethod (ResourceBroker& broker, ResourceRecover& recover)]
(https://github.com/ciscoruiz/emc2/blob/master/problems/03_nested_resources/dirty.cpp#L10)

Notice that one thread will yield its CPU slot to another thread when it cannot get any resource. Notice order of resources acquisition.

There will be only one thread running the recovery method:
> [void recoverMethod (ResourceBroker& broker, ResourceRecover& recover)] (https://github.com/ciscoruiz/emc2/blob/master/problems/03_nested_resources/dirty.cpp#L33)

The [main](https://github.com/ciscoruiz/emc2/blob/master/problems/03_nested_resources/dirty.cpp#L57)  method will create threads to run this two operations.

Notice that we are using a detached thread to manage recovery task, then you does not have to join to wait to finish this thread. It will terminate when the main program terminates. It is an usual way of doing background operations.

As you can imagine both list of resources must be mutually exclusive.
* Try to identify T1, T2, R1 and R2.
* Try to identify the problem of this program. You should have to use helgrind and DRD.
* Try to understand why/where/when threads start.
* Try to understand what threads are running.
* Try to understand why/where/when threads terminate.
* What would happen without join the thread?

## Solution
Try to change the code in dirty to solve the problem. There is two main ways to solve the problem.

The first way to solve the problem must be very straight forward, but you can read some cons about your possible solution in [Recursive Lock (Mutex) vs Non-Recursive Lock (Mutex)](http://stackoverflow.com/questions/187761/recursive-lock-mutex-vs-non-recursive-lock-mutex).

There is a second way to solve this problem but you should think about a solution based in logical layers. 