```c#
public void RunMyBatchJobExample()
{
    using (var executionContext = CreateTaskExecutionContext())
    {
        var startedOk = executionContext.TryStart();
        if (startedOk)
        {
            var blocks = GetListBlocks(executionContext);
            foreach (var blockContext in blocks)
                ProcessBlock(blockContext);
        }
    }
}

private ITaskExecutionContext CreateTaskExecutionContext()
{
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
    return client.CreateTaskExecutionContext("MyExampleApplication", "MyTask", taskExecutionOptions);
}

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

private List<string> GetItemsToProcess(ITaskExecutionContext executionContext)
{
    using (var criticalSection = executionContext.CreateCriticalSection())
    {
        bool csStartedOk = criticalSection.TryStart();
        if (csStartedOk)
        {
            // data identification here
            // get the last executed block and use its values to discriminate from unprocessed from processed data
            var lastBlock = executionContext.GetLastListBlock();
            return _myDataService.GetDataIdsToProcess(lastBlock);
        }
        else
        {
            throw new Exception("Failed to acquire a critical section");
        }
    }
}

private void ProcessBlock(IListBlockContext blockContext)
{
    try
    {
        blockContext.Start();

        foreach (var itemToProcess in blockContext.GetAllItems())
        {
            try
            {
                // do the processing
                // ...
                // ...

                blockContext.ItemComplete(itemToProcess);
            }
            catch(Exception)
            {
                blockContext.ItemFailed(itemToProcess);
            }
        }
    }
    catch (Exception ex)
    {
        blockContext.Failed();
        logger.Error(ex);
    }
    finally
    {
        blockContext.Complete();
    }
}
```