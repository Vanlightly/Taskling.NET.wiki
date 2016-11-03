## Using Critical Sections to Guarantee Block Isolation
When a task starts it needs to identify the data it will process. If two instances start close together it is possible that they will both identify the same data and so some data will be processed twice.

To prevent this, Taskling provides the creation of a critical section that applies across servers. In this example we get the last Date Range Block that was created and use it's end date as the start of the next range.
```c#
private IList<IDateRangeBlockContext> GetDateRangeBlocks(ITaskExecutionContext taskExecutionContext)
{
	using (var cs = taskExecutionContext.CreateCriticalSection())
	{
		if(cs.TryStart())
		{
			var startDate = GetDateRangeStartDate(taskExecutionContext);
			var endDate = DateTime.UtcNow;

			return taskExecutionContext.GetDateRangeBlocks(x => x.WithRange(startDate, endDate, TimeSpan.FromMinutes(30)));
		}
		throw new Exception("Could not acquire a critical section, aborted task");
	}
}

private DateTime GetDateRangeStartDate(ITaskExecutionContext taskExecutionContext)
{
	var lastBlock = taskExecutionContext.GetLastDateRangeBlock(LastBlockOrder.LastCreated);
	if (lastBlock == null)
		return DateTime.UtcNow.Add(_configuration.FirstRunTimeSpan);
	else
		return lastBlock.EndDate;
}
```

## Types of Block
### Ranges - Time Slices and Numeric Slices
Partitioning into ranges is possible when
- Your data is ordered temporally or numerically
- Tracking of work at a range block level is sufficient. 

The benefit of range blocks is that each batch or micro-batch can use the last block of the previous batch to determine the start of the current batch. So for a numeric block, if the id 13253424 was the end range of the last block then you can use that information and process data with ids of 13253425 and above for the current batch.

You can set the range block size according to your needs, though smaller often offers advantages:
- Smaller blocks are less likely to fail due to timeouts
- If a single data item causes a block to fail, then multiple smaller blocks will ensure that only one block of many fails and that small block can be automatically retried later.
- Small blocks when processed sequentially can reduce the memory footprint

Range blocks are treated as a single entity and either succeed or fail as a block. When you retry a block you will reprocess the whole block. So range blocks are suitable when you can store the results with a database transaction, or you write th results to a file (including FTP), any mechanism where the storage or action is a single atomic event. If you need to be able to track indivudal data items and/or retry individual items then List Blocks are more suitable. 

#### Time Slices (Date Range Blocks)
When your data has a date/time dimension that forms an ordered sequence, use Date Range Blocks to partition the data choosing a maximum time span for the blocks. With a partition size of 1 hour and 24 hours of data to process, you'll generate 24 blocks. Each block can then be processed by your logic sequentially or in parallel. 

Data with a Created or Modified Date column is an example of a good partition value. Date Range Blocks are not suitable for unordered date/time sequences.
Date Range blocks are tracked at a block level, their success or failure is logged as a whole. 

#### Numeric Slices (Numeric Range Blocks)
When your data is ordered by a numeric value, such as an auto-incrementing primary key, then you can partition the data into Numeric Range blocks choosing a maxium range size. With a range of 10000 items and a block size of 500, 20 blocks will be genrated. These blocks can then be processed by your logic sequentially or in parallel. 

### Lists (List Blocks)
Lists are suitable when one or more of the following match your situation
- Your data is unordered
- Your data is unstructured
- You need to be able to track individual data items.
- You want to only retry individual items that have failed.

List Blocks are partitioned on the number of items per block. So if you have 10000 items to process, and a block size of 500 then Taskling will generate you 20 List Blocks each of 500 data items. List Blocks and their items can be processed in parallel.

A great example is sending emails. You partition your data (ordered or unordered) into lists of data items and need to send an email for each item. If a single item fails then when the block is reprocessed you need to guarantee that you don't resend the emails for the data items that succeeded. Because List Blocks track each individual item you can select only the failed items to reprocess.
When data is unordered you can load that unordered data into list blocks and process each data item. Depending on your data source, you may need a way of marking that data as processed so the next time the job runs it does not try and process it again.
 
### Custom Data Structures (Object Blocks)
Object Blocks use generic types to allow you to store any class in them. Under the hood the class instance you pass to Taskling gets converted to JSON for persistent storage.
Object Blocks are tracked at a block level. They are the block to use when range and list blocks don't match your situation.