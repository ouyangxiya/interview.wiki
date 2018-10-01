### Serial Queue VS Concurrent Queue
* Serial/Consecutive queue

  Serial or consecutive, when the closure at the top of the queue gets pulled by iOS and operates until it ends, then pulls another queue element and so on.

* Concurrent/multithreaded queue
  
  when the system pulls a closure at the top of the queue and initiates its execution in a certain thread.

### Synchronous Methods Vs Asynchronous Methods
The sync method returns the control to the current queue after the entire task has been completed and thus, blocks the current queue. sync as opposed to the sync method, returns the control to the current queue immediately after the launch of the task on a different queue without waiting for it to end. So the async method does not block the task execution on the current queue.