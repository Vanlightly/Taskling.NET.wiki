Taskling tasks can auto recover from failure by reprocessing the failed blocks on the following execution. Taskling is not a runtime or a host framework so it cannot retry failed blocks by itself. The strategy is that every time your task runs it will look for previously failed blocks when you ask Taskling to generate new blocks (GetDateRangeBlocks/GetNumericRangeBlocks/GetListBlocks).

Taskling detects both Failed blocks and Dead blocks. You can configure a task to reprocess failed and dead blocks within a recent time period and up to a maximum number of retries. Each time your task executes Taskling will look for previous blocks that are dead or failed and return them with the new blocks. Let's look at an example.

Your batch task executes every hour with Date Range Blocks with the following configuration
 - a maximum time span of 15 minutes per block
 - maximum number of retries is 2, so that means three attempts in total can be made.
  
- Execution 1 starts at 01:00
	- Block 1 00:00 - 00:15 Ok
	- Block 2 00:15 - 00:30 Failed
	- Block 3 00:30 - 00:45 Failed
	- Block 4 00:00 - 01:00 Ok
	
- Execution 2 starts at 02:00
	- Block 2 00:15 - 00:30 Ok
	- Block 3 00:30 - 00:45 Failed
	- Block 5 01:00 - 01:15 Ok
	- Block 6 01:15 - 01:30 Ok
	- Block 7 01:30 - 01:45 Ok
	- Block 8 01:45 - 02:00 Ok
	
- Execution 3 starts at 03:01
	- Block 3 00:30 - 00:45 Failed
	- Block 9 02:00 - 02:15 Ok
	- Block 10 02:15 - 02:30 Ok
	- Block 11 02:30 - 02:30 Ok
	- Block 12 02:45 - 03:00 Ok
	- Block 13 03:00 - 03:01 Ok
	
- Execution 4 starts at 04:00
	- Block 14 03:01 - 03:16 Ok
	- Block 15 03:16 - 03:36 Ok
	- Block 16 03:36 - 03:46 Ok
	- Block 17 03:46 - 04:00 Ok
	
### Failed Blocks
When an exception occurs, or business logic mandates that a particular situation be marked as a failure then you call the Failed() method on the block. This tells Taskling that the block failed.

### Dead Blocks
Sometimes failures cannot be logged, such as when a ThreadAbortException occurs. In these situations even your log4net, NLog etc don't get the opportunity to log the demise of your batch task, the task simply dies without any warning or any evidence to suggest what happened. Most commonly this happens when you run tasks in web applications and
* IIS recycles the pool and gives all executing requests 90 seconds to finish. Any requests that are still going after 90 seconds are killed
* Deployments that shutdown and start the app pool
* Long running tasks can get killed by IIS

Taskling calls these Dead blocks. It detects dead blocks by using a Keep-Alive to signal that the task is running. When a task is in the In Progress state but the last Keep-Alive was past a configured time period Taskling knows that the task died.

### Reprocessing
Auto recovery via reprocessing works by executions looking for previous executions that failed. For tasks that execute frquently this is likely to be a sufficient time window for reprocessing.

If your task runs once per day then any reprocessing for that block will happen 24 hours later. If this is too late then you can
- run the task every X hours so that it detects a failure sooner. If it is the first task execution to run that day then it in processes the new data, if it is the second/third etc execution of the day then it only looks for failed and dead tasks, but does not process new data.
- create a second task that only looks for failed and dead blocks

All reprocessing options are set in configuration. See the [Configuration](https://github.com/Vanlightly/Taskling.NET/wiki/Configuration) page for details.