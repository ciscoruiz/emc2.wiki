# Introduction
One of the most difficult deadlock to solve is when your code needs to lock simultaneously two or more different resources. Once you lock two resources in no matter what order you always must follow that order, in other case sooner or later all your threads will become locked.

Suppose resources R1 and R2, and threads T1 and T2 which are running some different tasks and they are acting upon R1 and R2.

To do its task T1 locks R1 and then locks R2. To do its task T2 locks R2 and then locks R1. It starts with R1 and R2 in a release state.

Then T1 reserves R1 and then CPU scheduler gets it out. Then T2 starts to run and reserves R2 and then CPU scheduler gets it out. T1 tries to start but it is waiting for R2, it will get out of CPU, then T2 tries to start but it is waiting for R1 ... and so on. 

None of them will ever terminate, none of them will ever release its critical sections.