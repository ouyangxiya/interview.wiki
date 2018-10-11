### [Dispatch Queues](https://developer.apple.com/library/archive/documentation/General/Conceptual/ConcurrencyProgrammingGuide/OperationQueues/OperationQueues.html#//apple_ref/doc/uid/TP40008091-CH102-SW1)

#### Dispatch Queue types

* Serial 
* Concurrent 
* Main dispatch queue - globally available serial queue that executes tasks on the application’s main thread

#### Queue-Related Technologies

* Dispatch groups: Dispatch groups are a way to block a thread until one or more tasks finish executing. You can use this behavior in places where you cannot make progress until all of the specified tasks are complete.

```dispatch_queue_t queue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);
dispatch_group_t group = dispatch_group_create();
 
// Add a task to the group
dispatch_group_async(group, queue, ^{
   // Some asynchronous work
});
 
// Do some other work while the tasks execute.
 
// When you cannot make any more forward progress,
// wait on the group to block the current thread.
dispatch_group_wait(group, DISPATCH_TIME_FOREVER);
 
// Release the group when it is no longer needed.
dispatch_release(group);
```


* Dispatch semaphores: Dispatch semaphores call down to the kernel only when the calling thread needs to be blocked because the semaphore is unavailable. Using Dispatch Semaphores to Regulate the Use of Finite Resources.
```
// Create the semaphore, specifying the initial pool size
dispatch_semaphore_t fd_sema = dispatch_semaphore_create(getdtablesize() / 2);
 
// Wait for a free file descriptor
dispatch_semaphore_wait(fd_sema, DISPATCH_TIME_FOREVER);
fd = open("/etc/services", O_RDONLY);
 
// Release the file descriptor when done
close(fd);
dispatch_semaphore_signal(fd_sema);
```

* Dispatch sources： You can use dispatch sources to monitor events such as process notifications, signals, and descriptor events among others. When an event occurs, the dispatch source submits your task code asynchronously to the specified dispatch queue for processing。

Timer dispatch， Signal dispatch， Descriptor sources ， Process dispatch sources， Mach port dispatch sources，Custom dispatch sources

### [Operation Queue](https://developer.apple.com/library/archive/documentation/General/Conceptual/ConcurrencyProgrammingGuide/OperationObjects/OperationObjects.html#//apple_ref/doc/uid/TP40008091-CH101-SW1)

#### Operation Objects
An operation object is an instance of the NSOperation class (in the Foundation framework) that you use to encapsulate work you want your application to perform.

* NSInvocationOperation：   invokes the selector you specify on the object you specify
* NSBlockOperation：  A class you use as-is to execute one or more block objects concurrently.
* NSOperation:  The base class for defining custom operation objects

#### Operation objects key features
* the establishment of graph-based dependencies between operation objects
[addDependency:](https://developer.apple.com/documentation/foundation/nsoperation/1412859-adddependency)
* an optional completion block, which is executed after the operation’s main task finishes.
[setCompletionBlock:](https://developer.apple.com/documentation/foundation/nsoperation/1408085-completionblock)
* monitoring changes to the execution state of your operations using KVO notifications. 
* prioritizing operations and thereby affecting their relative execution order.[setQueuePriority:](https://developer.apple.com/documentation/foundation/operation/1411204-queuepriority)
* Support for canceling semantics that allow you to halt an operation while it is executing. Call cacel method.

#### Concurrent Versus Non-concurrent Operations


### Global Dispatch Queues

* Main queue - UI manipulations (first priority f GDQ)

`let main = DispatchQueue.main`
* Four backgroud queues with different QoS capabilities and prioprities

Highiest priority:

`let userInteractiveQueue = DispatchQueue.global(qos: .userInteractive)`

`let userInitiatedQueue = DispatchQueue.global(qos: .userInitiated)`

`let utilityQueue = DispatchQueue.global(qos: .utility)`

Lowest priority:

`let backgroundQueue = DispatchQueue.global(.background)`

Default priority:

`let defaultQueue = DispatchQueue.global()`


