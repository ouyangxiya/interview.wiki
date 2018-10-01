### Serial Queue VS Concurrent Queue
* Serial/Consecutive queue

  Serial or consecutive, when the closure at the top of the queue gets pulled by iOS and operates until it ends, then pulls another queue element and so on.

* Concurrent/multithreaded queue
  
  when the system pulls a closure at the top of the queue and initiates its execution in a certain thread.

