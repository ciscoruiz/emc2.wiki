## Solution

The current source code is using the expression to acquire and release the mutex:

```c++ 
std::unique_lock <std::mutex> guard (m_mutex); 
```

It will lock any thread (including current owner) that tries to acquire the mutex again.
***
The [first and basic solution](https://github.com/ciscoruiz/emc2/blob/master/solutions/02_auto_deadlock/clean_code_01.cpp) would change the code to using a re-entrant version of the RAII 

```c++ 
std::unique_lock <std::recursive_mutex> guard (m_mutex);
```

The recursive mutex will allow the owner to acquire the mutex more than one time.

The cons of this re-entrant mutext could be that it offers a lower performance.

***
The  [second solution](https://github.com/ciscoruiz/emc2/blob/master/solutions/02_auto_deadlock/clean_code_02.cpp) would define two logical layers, the first layer will be public and it will synchronize access to private members and data. This private members will receive mutex acquired for the first layer as argument to ensure all data member are protected as it is expected.

```c++
public:
   int32_t foo () noexcept {
      std::unique_lock <std::mutex> guard (m_mutex);
      return foo (guard);
   }

   int32_t goo () noexcept {
      std::unique_lock <std::mutex> guard (m_mutex);
      goo (guard);
      return 0;
   }

private:
   int32_t foo (std::unique_lock <std::mutex>& guard) noexcept {
      if (m_fooCounter == 5) {
         m_fooCounter = 0;
         return goo (guard);
      }

      return ++ m_fooCounter;
   }
   
   int32_t goo (std::unique_lock <std::mutex>& guard) noexcept {
     return ++ m_gooCounter;
   }  
```

First layer (public members) will only create an mutex to assure exclusive access to the second layer (private members).

Notice that private-foo member will call private-goo member which ensure there will be no re-acquisition of the mutex received as argument.







