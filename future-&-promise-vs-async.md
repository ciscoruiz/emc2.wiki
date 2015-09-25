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
>usual Result=2.14748e+09 Time=274 ms<br/>
>promiseAndFuture Result=2.14748e+09 Time=181 ms<br/>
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
>$ ./future<br/>
>usual Result=2.14748e+09 Time=274 ms<br/>
>promiseAndFuture Result=2.14748e+09 Time=181 ms<br/>
>usingSync Result=2.14748e+09 Time=179 ms<br/><br/>


