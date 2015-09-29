## Statement
RAII is the acronym for [Resource Acquisition Is Initialization](https://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization)

This meant that we must not work with mutex directly, we must lock/unlock then by using any class new C++11 has available as RAII structure. This will assure that any mutex will remain blocked after an unexpected termination of the mutex owner happens.

You should study/compile/run the [source code](https://github.com/ciscoruiz/emc2/blob/master/problems/01_RAII/dirty.cpp):
>cd problems/01_RAII<br/>
>make<br/>
>./dirty<br/> 

Notice that we can start a thread passing one static method (*withdraw*) and a list of arguments that match with the signature of the method. Now it is really easy to create a new thread.

```c++
// This method will be called from every thread
void withdraw  (Account& account, const int32_t value)
{
   try {
      for (int32_t ii = 0; ii < withdrawLoop; ++ ii) {
         account.withdraw (value);
      }
   }
   catch (std::runtime_error& ex) {
      std::cout << pthread_self () << " Exception=" << ex.what () << std::endl;
   }
}

...
...
...

void main () {
   // Creates every thread and start it by running static method withdraw. The method will
   // receive the arguments that have been passed in the thread constructor.
   for (int ii = 0; ii < maxThread; ++ ii) {
      threads.push_back (std::thread (withdraw, std::ref (account), withdrawValue));
   }
}
```
The small source code is trying to subtract from an account until there is any money in it. Then something happens.

## Let's start
* Try to understand why/where/when threads start.
* Try to understand what threads are running.
* Try to understand why/where/when threads terminate.
* What would happen without join the thread?

## Solution
Try to change this dirty code to solve the problem. [[Suggested solution|Solution RAII]]
