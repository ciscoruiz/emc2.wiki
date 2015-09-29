## Solution
In this problem the first solution is NEVER user lock/unlock to adquire a mutex.

```c++
   void withdraw (int32_t value) throw (std::runtime_error) {
      common::Trace trace ("withdraw");

      m_mutex.lock ();
      
      if (m_balance < value)
         throw std::runtime_error ("Out of balance");

      m_balance -= value;

      std::cout << pthread_self () << " Balance=" << m_balance << std::endl;

      m_mutex.unlock ();
   }
```
As you can imagine when the exception was thrown the mutex will remain locked, you should unlock before it goes out of its scope. And you should take care of every exception that could be thrown for code between the lock and the unlock. After the exception every other thread that tries to lock will remain block forever because the mutex was not unlocked.

The solution is to use some of the RAII's structure that c++11 offers to us, the new revision would be something like that:

```c++
   void withdraw (int32_t value) throw (std::runtime_error) {
      common::Trace trace ("withdraw");

      std::unique_lock <std::mutex> guard (m_mutex);
      
      if (m_balance < value)
         throw std::runtime_error ("Out of balance");

      m_balance -= value;

      std::cout << pthread_self () << " Balance=" << m_balance << std::endl;
   }
```

No matter what happens in this method the mutex will always be unlocked before going out of scope.

Go [here](https://github.com/ciscoruiz/emc2/tree/master/solutions/01_RAII) to see and run the full revision 

