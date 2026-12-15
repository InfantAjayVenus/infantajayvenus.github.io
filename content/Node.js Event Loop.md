---
tags:
  - nodejs
---
- A script gets loaded to the execution frame and the main module starts execution
- Each line is interpreted and executed synchronously
- When an asynchronous operation (Promise(I/O call, Network call), Timers etc.,) is encountered, the operation is executed, registered to OS through libuv and the respective callback is registered.
- Once the synchronous execution of main module is completed, the Event loop is started and the execution enters the timers phase
- The timer phase looks for any expired timer callbacks and executes those callbacks similar to how main module was executed.
- Once the timer queue is drained of all expired timers, the execution moves on to completing the pending callbacks.
	- These pending callbacks are usually from low-level errors that are reported by thee OS during some I/O or N/W operations
	- This phase comes in early as a `Fail fast` approach towards error handling.
- Upon draining the pending callbacks, the event loop enters the poll phase
- In the poll phase, the event loop executes all callbacks in the queue that are pushed upon completing I/O operations.
- Once all callbacks are completed, the event loop stays on the poll phase waiting for any I/O operations to be completed.
- The event loop exits the poll phase on below conditions
	- A callback was scheduled using `setImmediate`
	- A timer has expired
- Upon exiting the poll phase, the event loop enters the "idle/prepare" phase, which is internal to Node for housekeeping purposes.
- Followed by that is the check phase, where all callbacks scheduled by `setImmediate` are executed.
- Once the callbacks in check phase are drained, the event loop exits the check phase and enters the "Close Callbacks" phase.
- In close callbacks phase, all the callbacks scheduled by clean up operations like `socket.on('close',...)` etc., are executed.
- Once all the queue of close callbacks are drained, the event loop enters into the timers phase again thus starting a new `Tick`.
#### Micro-Task and nextTick
 All the previously mentioned logic is applicable only for callbacks that are scheduled synchronously and are considered macro-tasks. 
 All nextTick callbacks and micro-tasks (promises and others pushed to the micro-task queue using the global `queueMicrotask` function)  are executed more often in that exact order, i.e., nextTick queue is drained followed by micro-task queue.
 To be specific,
 - Right after the main module execution is completed, before entering the timers phase
 - Right after completing the execution of each individual callback in every phase