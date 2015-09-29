# Solution

The current code has the problem that ___recoveryMethod___ and ___brokerMethod___ are acquiring resources in a different order.

The first one need to lock access to the list of _offline_ resources and then, if any of them are recovered it will need to lock access to the list of _available_ resources.

The second one need to lock access to the list of _available_ resources, and when any of them fails it will need to lock access to the list of _offline_ resources.

***

The [first solution](https://github.com/ciscoruiz/emc2/blob/master/solutions/03_nested_resources/clean_code_02.cpp) consists in acquire the mutex in the same order in every part of code that needs a critical section which R1 and R2 acquired simultaneosly.

***

The [second solution](https://github.com/ciscoruiz/emc2/blob/master/solutions/03_nested_resources/clean_code_01.cpp) consists in using method [std::lock](http://en.cppreference.com/w/cpp/thread/lock) which receives the list of mutexs to acquire, it will asure that they are acquired successfully no matters what order they were acquired by other threads.

Then instead of using a default RAII to acquire mutex we will use:

```c++
  for (int ii = 0; ii < 1000; ++ ii) {
      std::lock (recover.getMutex (), broker.getMutex ());
   
      std::unique_lock <std::mutex> r2 (recover.getMutex (), std::adopt_lock);            
      std::unique_lock <std::mutex> r1 (broker.getMutex (), std::adopt_lock);
...
...
...
}
```

r1 and r2 does not acquire the associated mutex, they will inherit the locks done by previous call to [std::lock](http://en.cppreference.com/w/cpp/thread/lock), but they will release the mutex when they reach the end of the scope r1 and r2.




