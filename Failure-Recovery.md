Taskling identifies two types of failed jobs:
* Failed - The job failed and was able to register the failure before ending.
* Dead - The job failed hard and was not able to register its demise. This can occur with failures such as ThreadAbortExceptions.

## Reprocessing Failed Job Instances
### Tasks with Range Blocks
Range Blocks that are identified as Failed are reprocessed as a whole. It is recommended to create small blocks so that failures can be isolated and reprocessed in smaller batches. One job for processing an entire month could fail when processing data for one day, but the entire block will need to be reprocessed. However if the work was partitioned by day then just that day would need reprocessing.

The reprocessing options are defined in the fluent interface. If you don't specify the behavior of reprocessing then no reprocessing is performed.

ReprocessFailedTasks accepts a TimeSpan. This TimeSpan defines how far back in the past to look for failed tasks. A failed task is defined as having one or more blocks which have failed. Only the failed or not executed blocks are reprocessed. So if a job instance had 10 blocks, 5 succeeded, 3 failed and 2 did not execute at all then only the 3 failed and 2 not executed would be reprocessed.

```c#
var range = GetDateRangeToProcess(executionContext);
var maxBlockRange = new TimeSpan(0, 30, 0);
var rangeBlocks = executionContext.GetRangeBlocks(x => x.AsDateRange(range.Item1, range.Item2, maxBlockRange)
    .ReprocessFailedTasks(new TimeSpan(1, 0, 0, 0))
    .MaximumBlocksToGenerate(10));
```

### Tasks with List Blocks
List Blocks are reprocessed at a list item level. Any items that were either registered as failed or not executed are reprocessed. 
```c#
var values = new List<string>() {"A", "B", "C", "D", "E", "F", "G", "H", "I"};
short maxBlockSize = 4;
var listBlocks = executionContext.GetListBlocks(x => x.WithSingleUnitCommit(values, maxBlockSize)
    .ReprocessFailedTasks(new TimeSpan(1, 0, 0, 0))
    .MaximumBlocksToGenerate(10));
```

## Reprocessing Dead Job Instances
### How Job Instances Are Identified as Dead
Taskling offers two approaches to dead instance detection.
* Expired Keep Alive
* Time Period Since Start

### Keep Alive Death Detection
When you start an ITaskExecutionContext you specify that it should send a keep alive including:
* The keep alive interval
* The time period without receiving a keep alive that signals that the instance has died

```c#
var settings = new SqlServerClientConnectionSettings()
{
    ConnectionString = myConnectionString,
    ConnectTimeout = new TimeSpan(0, 0, 1, 0)
};

var taskExecutionOptions = new TaskExecutionOptions()
{
    TaskDeathMode = TaskDeathMode.KeepAlive,
    KeepAliveInterval = new TimeSpan(0, 0, 0, 30),
    KeepAliveDeathThreshold = new TimeSpan(0, 0, 2, 0)
};

var client = new SqlServerTasklingClient(settings);
using (var executionContext = client.CreateTaskExecutionContext("MyApplication", "MyTask", taskExecutionOptions))
{
  ...
}
```

In this case, we have a 30 second keep alive and we say that the job has died if more than 2 minutes pass without receiving that keep alive.            

### Time Period Since Start Death Detection
In this case we say that if the job has not registered that it has completed after X time period then it must have died. So for example, we have a job that should take 5 minutes to run, we can set the time period to 1 hour. After that period we think it must be dead.

```c#
var taskExecutionOptions = new TaskExecutionOptions()
{
    TaskDeathMode = TaskDeathMode.Override,
    OverrideThreshold = new TimeSpan(1, 0, 0)
};
```

### Configuring Dead Instance Reprocessing
As with Failed tasks, only blocks or list items that failed or not executed are reprocessed.

ReprocessDeadTasks accepts a TimeSpan which specifies how far back in time to look for dead instances.

```c#
var range = GetNumericRangeToProcess(executionContext);
var maxBlockRange = 100;
var blocks = executionContext.GetRangeBlocks(x => x.AsNumericRange(range.Item1, range.Item2, maxBlockRange)
    .ReprocessDeadTasks(new TimeSpan(1, 0, 0, 0))
    .MaximumBlocksToGenerate(10));
```
