## Summary
The TaskExecutionContext is the principle object for managing a batch job instance. It has the following responsibilities:
* Requesting an Execution Token
* Returning an Execution Token
* Logging START, CHECKOINT, ERROR and END events
* Getting Blocks

It implements IDisposable where it returns its token and logs its end.

## Methods
### bool TryStart()
It attempts to acquire a token and it logs its start. If it fails to acquire a token it returns false.

### void Complete()
The token is return and the end is logged.

### void Checkpoint(string checkpointMessage)
Logs a CHECKPOINT event with message.

### void Error(string errorMessage)
Logs an ERROR event with message.

### ICriticalSectionContext CreateCriticalSection()
Returns a new ICriticalSectionContext which is responsible for acquiring a critical section. See the [ICriticalSectionConetxt](https://github.com/Vanlightly/Taskling.NET/wiki/ICriticalSectionContext) page for more details.

### IList<IRangeBlockContext> GetRangeBlocks(Func<FluentRangeBlockDescriptor, IFluentBlockSettingsDescriptor> fluentBlockRequest)
Using a fluent interface, it returns a collection of IRangeBlockContexts which are responsible for logging the status and activity of range blocks.

```c#
var range = GetNumericRangeToProcess(executionContext);
var maxBlockRange = 100;
var blocks = executionContext.GetRangeBlocks(x => x.AsNumericRange(range.Item1, range.Item2, maxBlockRange)
    .ReprocessDeadTasks(new TimeSpan(1, 0, 0, 0))
    .MaximumBlocksToGenerate(10));
```

### IList<IListBlockContext> GetListBlocks(Func<FluentListBlockDescriptorBase, IFluentBlockSettingsDescriptor> fluentBlockRequest)
Using a fluent interface, it returns a collection of IListBlockContexts which are responsible for logging the status and activity of list blocks.

```c#
private List<IListBlockContext> GetListBlocks(ITaskExecutionContext executionContext)
{
    var listToProcess = GetItemsToProcess(executionContext);
    short maxBlockSize = 500;
    return executionContext.GetListBlocks(x => x.WithPeriodicCommit(listToProcess, maxBlockSize, BatchSize.Hundred)
                            .ReprocessFailedTasks(new TimeSpan(1, 0, 0, 0))
                            .ReprocessDeadTasks(new TimeSpan(1, 0, 0, 0))
                            .MaximumBlocksToGenerate(10))
                            .ToList();
}
```

### RangeBlock GetLastDateRangeBlock()
Returns the last date range block. This is required for identifying the next range of dates to process.

### RangeBlock GetLastNumericRangeBlock()
Returns the last numeric range block. This is required for identifying the next range of numbers to process.

### ListBlock GetLastListBlock()
Returns the last list block. This is required for identifying the next range of data to process.