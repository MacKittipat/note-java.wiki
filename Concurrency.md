## Multithreaded
* Programs that can run more than one thread at once.
  * Process based, allows computer to run two or more programs concurrently.
  * Thread based, a single program can perform two or more tasks simultaneously.

## Synchronization
* Once a thread is inside a synchronized method, no other thread can call any other synchronized method on the same object.
* Guarantee code will be executed by one thread a the time.

## Create Thread
* Extend Thread class.
* Implement Runnable interface and instantiate an object of type Thread.

## Dead Lock
* Error when 2 or more thread are blocked and waiting for each other.

## Thread Safe
* Thread safe code is code that will work even if many Threads are executing it simultaneously.
* A class is thread-safe if it behaves correctly when accessed from multiple threads

## Thread Pool
* Thread Pool is a collection of pre-initialized threads. 
* Thread Pool are created when application start. It reduce overhead when create Thread.

## Executor 
* Use for create Thread Pool

## References :
* https://www.callicoder.com/java-concurrency-multithreading-basics/