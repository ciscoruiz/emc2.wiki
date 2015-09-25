# Statement 

_Divide and Conquer_ using futures and promises or async methods.

With this three new classes defined by C++11 we can get lot of benefits from multithreading programing but in an easier way. We are going to calculate the next mathematical formula in three different ways:
>R = max(values) - min(values) + Sum(values)

We _values_ is a random list of 100 M of integers.

We are going to solve a very easy problem in three different ways, we will take note of the time needed to make the calculation:

* First case we are going to calculate every part of R in a sequential way.

* Second case we are going to calculate every part of R in a parallel way by using threads and the corresponding promise and future.

* Third case we are going to calculate every part of R in a parallel way by using std::async.

>$ ./future<br/>
>usual Result=2.14748e+09 Time=276 ms<br/>
>promiseAndFuture Result=2.14748e+09 Time=184 ms<br/>
usingSync Result=2.14748e+09 Time=183 ms<br/><br/>
>$ ./future<br/>
>usual Result=2.14748e+09 Time=276 ms<br/>
>promiseAndFuture Result=2.14748e+09 Time=198 ms<br/>
>usingSync Result=2.14748e+09 Time=179 ms<br/><br/>
>$ ./future<br/>
>usual Result=2.14748e+09 Time=276 ms<br/>
>promiseAndFuture Result=2.14748e+09 Time=207 ms<br/>
>usingSync Result=2.14748e+09 Time=179 ms<br/><br/>
>$ ./future<br/>
>usual Result=2.14748e+09 Time=278 ms<br/>
>promiseAndFuture Result=2.14748e+09 Time=176 ms<br/>
>usingSync Result=2.14748e+09 Time=189 ms<br/><br/>
>$ ./future<br/>
>usual Result=2.14748e+09 Time=278 ms<br/>
>promiseAndFuture Result=2.14748e+09 Time=173 ms<br/>
>usingSync Result=2.14748e+09 Time=179 ms<br/><br/>

You can see the first way is always the slowest one. The second one is slightly faster than the third one, but is easy to explain because std::async has to deal with lot of details that our custom solution can ignore.

#Conclusions

* The [sequential algorithm](https://github.com/ciscoruiz/emc2/blob/master/solutions/06_future/future.cpp#L46) which calculates the expression R has about 10 lines of code, but it is around 30% slower that parallel algorithms.

* The [future & promise algorithm](https://github.com/ciscoruiz/emc2/blob/master/solutions/06_future/future.cpp#L77) which calculates the expression R has about 30 lines of code, it is around 30% faster that sequential algorithms, but you have to write lot of code to perform the tasks. You have to think about how to run threads, how to join them, etc, etc.

* The [async algorigthm](https://github.com/ciscoruiz/emc2/blob/master/solutions/06_future/future.cpp#L104) which calculates R expression has about 15 lines of code, it is around 30% faster that sequential algorithm. I think it is offering the best relation between performance and complexity of the code. You could get similar performance to a pure future&promise solution but you only has to use an very high abstraction level to get the best of multithreading.
