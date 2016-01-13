# Using Blocks
There are two main types of blocks.

## Types of Block
### Range Blocks
A Range Block defines a range of data to be processed and they come in two flavors:
* Date Range
* Numeric Range

Range Blocks are suitable when there is some kind of ordered sequence of data, such as dates or auto incrementing ids.

Range Blocks are tracked as a single unit. The success or failure of a block is as a whole. So use Range Blocks when you have a suitable ordered data set and you need to register the blocks success or failure like a single transaction. Because only the start and end of the range is specified it is not possible to track sub sets of the range. If you need that then either split the work into smaller ranges or use List Blocks.

### List Blocks
When there is no ordered sequential range of data that can be used to identify the data to be processed, we can store the data ids in a list. An example would be flight numbers: EXB8749, EXB1963, BSX4725, or GUID/UUID values.

Another use case is that you do have an ordered range but you need to track individual items in that range. For example, you have to process ids 1000-1999. Each id needs to be processed and committed individually. Using a ListBlock means that you can track each id separately and if one fails then it can be processed again in a following job instance.

ListBlocks could be very large with a very short processing time. Persisting the state of every item, one by one, as the job executes could put pressure on the database server. So you have three options regarding the persistence of item status:
* Single Unit Commit - After finishing the processing of an item, persist this state change to the database
* Periodic Commit - Persist item status changes every X number of items in a small batch
* Batch Commit At End - Persist all item status changes in a single batch.

Where performance is gained, consistency is lost. If a hard failure occurs such as a ThreadAbortException then uncommitted state changes will cause double processing of items to occur.

## Block Reprocessing
When a RangeBlock fails it can be reprocessed in a future job instance. When an item in a ListBlock fails it can also be reprocessed in a future job instance.
Dead blocks, those that died without registering their end, can also be reprocessed.

## Example Code

A job that splits its work into up to 10 Date Range Blocks, reprocessed failed instances in the last 24 hours and reprocesses dead job instances between 1 hour and 24 hours ago.
```c#
var fromDate = DateTime.UtcNow.AddHours(-12);
var toDate = DateTime.UtcNow;
var maxBlockRange = new TimeSpan(0, 30, 0);
var rangeBlocks = executionContext.GetRangeBlocks(x => x.AsDateRange(fromDate, toDate, maxBlockRange)
    .ReprocessFailedTasks(new TimeSpan(1, 0, 0, 0))
    .ReprocessDeadTasks(new TimeSpan(1, 0, 0, 0), new TimeSpan(0, 1, 0, 0))
    .MaximumBlocksToGenerate(10));
```

A job that splits its work into up to 10 Numeric Range Blocks, reprocessed failed instances in the last 24 hours and reprocesses dead job instances between 1 hour and 24 hours ago.
```c#
var fromNumber = 1000;
var toNumber = 3000;
var maxBlockRange = 100;
var blocks = executionContext.GetRangeBlocks(x => x.AsNumericRange(fromNumber, toNumber, maxBlockRange)
    .ReprocessFailedTasks(new TimeSpan(1, 0, 0, 0))
    .ReprocessDeadTasks(new TimeSpan(1, 0, 0, 0), new TimeSpan(0, 1, 0, 0))
    .MaximumBlocksToGenerate(10));
```

A job that splits its work into up to 10 List Blocks, persists list item tracking one by one, reprocesses failed instances in the last 24 hours and reprocesses dead job instances between 1 hour and 24 hours ago.
```c#
var values = new List<string>() {"A", "B", "C", "D", "E", "F", "G", "H", "I"};
short maxBlockSize = 4;
var listBlocks = executionContext.GetListBlocks(x => x.WithSingleUnitCommit(values, maxBlockSize)
    .ReprocessFailedTasks(new TimeSpan(1, 0, 0, 0))
    .ReprocessDeadTasks(new TimeSpan(1, 0, 0, 0), new TimeSpan(0, 1, 0, 0))
    .MaximumBlocksToGenerate(10));
```

A job that splits its work into up to 10 List Blocks, persists list item tracking every 50 items, reprocesses failed instances in the last 24 hours and does not reprocess dead job instances.
```c#
var values = new List<string>() {"A", "B", "C", "D", "E", "F", "G", "H", "I"};
short maxBlockSize = 4;
var listBlocks = executionContext.GetListBlocks(x => x.WithPeriodicCommit(values, maxBlockSize, BatchSize.Fifty)
    .ReprocessFailedTasks(new TimeSpan(1, 0, 0, 0))
    .MaximumBlocksToGenerate(10));
```

A job that splits its work into up to 10 List Blocks, persists list item tracking once (at the end of the job), does not reprocess failed instances and reprocesses dead job instances between 1 hour and 24 hours ago.
```c#
var values = new List<string>() {"A", "B", "C", "D", "E", "F", "G", "H", "I"};
short maxBlockSize = 4;
var listBlocks = executionContext.GetListBlocks(x => x.WithBatchCommitAtEnd(values, maxBlockSize)
    .ReprocessDeadTasks(new TimeSpan(1, 0, 0, 0), new TimeSpan(0, 1, 0, 0))
    .MaximumBlocksToGenerate(10));
```