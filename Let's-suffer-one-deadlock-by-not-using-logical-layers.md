## Statement

We have bad news, you do not need more than one thread and one Mutex to generate a deadlock, as you can see you can generate it with only one thread and only one mutex which is being misused.

The good news is that this pattern of failure is easy to detect and it could be not much difficult to solve.
