# Statement

There could be dozen of ways to synchronize threads to perform some complex task. There is lot of ways to divide the full operation into smaller pieces, then every piece will be done by some thread. 

Write your program to write text: _Pim-pam,Pim-pam-pum,Chim-pum_ on the screen. You must synchronize three or more thread to write this text.

Don’t be limited to std::mutex, and take a quick look page 4  [Simpler Multithreading in C++0x](http://www.devx.com/SpecialReports/Article/38883).
