##  some basic questions 
*   Concurrency. Do you understand threads, deadlock, and starvation? Do you know how to parallelize algorithms? Do you understand consistency and coherence?
* *  A lock occurs when multiple processes try to access the same resource at the same time.A deadlock occurs when the waiting process is still holding on to another resource that the first needs before it can finish. Live-lock refers to processes which prevent each other from progressing, but do not actually block the execution. For instance, they might continually cause each other to rollback transactions, neither ever being able to finish them.
* *  Both processes and threads are independent sequences of execution. The typical difference is that threads (of the same process) run in a shared memory space, while processes run in separate memory spaces
* * In a livelock, no thread makes progress but they keep executing. (In a deadlock, they don't even keep executing). When starving, some thread(s) DO make progress and some thread(s) aren't executing.When it comes to starvation, the definition I heard is: Suppose it is possible to specify an infinite path of execution (interlace) consistent with assumptions (semaphore semantics, OS scheduler behaviour...) such that thread T is suspended waiting for some resource and never resumed, even if it was possible infinitely many times. Then T is called starving.But the practice doesn't match that. Suppose two threads execute critial section in an infinite loop. Your synchronization code allows the first thread to enter the critial section once per hour. Is it starvation? Both threads are allowed to progress, but the first one is doing its work painfully slowly.You are asking if every starvation is caused by waiting for some resource. I'd say - yes.A thread can be suspended:(1) on some blocking system call - waiting on/acquiring a mutex, semaphore, conditional variable; write(), poll() etc.(2) on some nonblocking operation - like performing computations.Starving on (1) is starving on resources (mutexes, buffer etc.).Starving on (2) is starving on CPU - you can regard it as a resource. If it happens, the problem is with scheduler.

python multiprocessing 

`from multiprocessing import Pool`

`def f(x):`
    `return x*x`

`with Pool(5) as p:`
    `print (p.map(f,[1,2,3]))`
### https://docs.python.org/3/library/multiprocessing.html
Cache-coherence protocol is to maintain consistency between multiple local copies of shared data

*   Networking. Do you roughly understand IPC and TCP/IP? Do you know the difference between throughput and latency, and when each is the relevant factor?
* * Interprocess communication (IPC) is a set of programming interfaces that allow a programmer to coordinate activities among different program processes that can run concurrently in an operating system. This allows a program to handle many user requests at the same time.

*   Abstraction. You should understand the systems you’re building upon. Do you know roughly how an OS, file system, and database work? Do you know about the various levels of caching in a modern OS?
*   Real-World Performance. You should be familiar with the speed of everything your computer can do, including the relative performance of RAM, disk, SSD and your network.
*   Estimation. Estimation, especially in the form of a back-of-the-envelope calculation, is important because it helps you narrow down the list of possible solutions to only the ones that are feasible. Then you have only a few prototypes or micro-benchmarks to write.
*   Availability and Reliability. Are you thinking about how things can fail, especially in a distributed environment? Do know how to design a system to cope with network failures? Do you understand durability?

DNS: domain name system
CDN: content delivery network,is a system of distributed servers (network) that deliver pages and other Web content to a user,
based on the geographic locations of the user, the origin of the webpage and the content delivery server.

## scalabity for database
* path1: more RAM, more RAM, sharding 
* path2: use noSQL method, for example, mongoDB
* use cache 

