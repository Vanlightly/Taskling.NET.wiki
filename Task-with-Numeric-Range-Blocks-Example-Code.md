Note that:
- version 1.X is a synchronous API in .NET 3.5
- version 2.X is .NET Standard 2.0/.NET 4.5 that uses async/await on all calls

The code examples show the old synchronous 1.X version.

## Travel Insights Task with Numeric Range Blocks
This example shows how Taskling is used in a task that generates travel insights about journeys.

Key concepts in this code example are in the comments above each method.

```c#
public class TravelInsightsAnalysisService
{
    private ITasklingClient _tasklingClient;
    private IMyApplicationConfiguration _configuration;
    private IJourneysRepository _travelDataService;
    private ITravelInsightsRepository _travelInsightsService;

    // This example assumes the best practice of using of an IoC Container such as Autofac, Ninject etc, the 
    // ITasklingClient is injected via the constructor
    public TravelInsightsAnalysisService(ITasklingClient tasklingClient,
        IMyApplicationConfiguration configuration,
        IJourneysRepository myTravelDataService,
        ITravelInsightsRepository travelInsightsService)
    {
        _tasklingClient = tasklingClient;
        _configuration = configuration;
        _travelDataService = myTravelDataService;
        _travelInsightsService = travelInsightsService;
    }

    // -- Create Task Execution Context --
    // An ITaskExecutionContext is created by the ITasklingClient with an application and task name that uniquely 
    // identifies it.
    // -- Try Start --
    // If a concurrency limit has been configured then TryStart may return a false value. A false value would mean 
    // that the concurrency limit has already been reached and so this context cannot start. In that case any 
    // further calls to that context will fail. By default TryStart will make three attempts with a 20 second wait 
    // between each one. So a false will be returned after 60 seconds. There is an overload that takes a TimeSpan 
    // and an attempt count so you can change that default behaviour
    public void RunBatchJob()
    {
        using (var taskExecutionContext = _tasklingClient.CreateTaskExecutionContext("MyApplication", "MyBatchJob"))
        {
            if (taskExecutionContext.TryStart())
            {
                RunTask(taskExecutionContext);
            }
        }
    }

    // -- Get Blocks and Iterate Pattern --
    // This is the normal pattern of tasks that use Taskling
    // Get some blocks then iterate over them and process them
    // -- Complete Task --
    // Complete() is called on the ITaskExecutionContext to register the completion of the task
    private void RunTask(ITaskExecutionContext taskExecutionContext)
    {
        try
        {
            var numericRangeBlocks = GetNumericRangeBlocks(taskExecutionContext);
            foreach (var block in numericRangeBlocks)
                ProcessBlock(block);

            taskExecutionContext.Complete();
        }
        catch (Exception ex)
        {
            taskExecutionContext.Error(ex.ToString(), true);
        }
    }

    // -- Critical Section --
    // This method uses a critical section to protect the data identification phase of the task. If two tasks execute
    // at the same time then the code inside the critical section can only be executed by one task at a time and 
    // there is no chance for identifying the same data in both tasks
    // -- Last Block --
    // The previous block is used to identify the id/number of the start of the next range of data
    // The maximum JourneyId of the source data marks the end of the numeric range to be processed
    // The first time this task is ever run there is no previous block, so we just use the max JourneyId 
    // instead. If the EndNumber of the last block is the same as the maximum JourneyId then there is no
    // new data to process and GetNumericRangeBlocks(x => x.OnlyOldNumericBlocks()) is called meaning that
    // no new blocks would be generated, only previously failed blocks would be returned (if reprocessing is configured)
    private IList<INumericRangeBlockContext> GetNumericRangeBlocks(ITaskExecutionContext taskExecutionContext)
    {
        using (var cs = taskExecutionContext.CreateCriticalSection())
        {
            if (cs.TryStart())
            {
                long startNumber;
                var lastBlock = taskExecutionContext.GetLastNumericRangeBlock(LastBlockOrder.LastCreated);
                var maxJourneyId = _travelDataService.GetMaxJourneyId();

                // if this is the first run then just process the current max id
                if (lastBlock == null)
                {
                    startNumber = maxJourneyId;
                }
                // if there is no new data then just return any old blocks that have failed or died
                else if (lastBlock.EndNumber == maxJourneyId)
                {
                    return taskExecutionContext.GetNumericRangeBlocks(x => x.OnlyOldNumericBlocks());
                }
                // startNumber is the next unprocessed id
                else
                {
                    startNumber = lastBlock.EndNumber + 1;
                }

                int maxBlockSize = 500;
                return taskExecutionContext.GetNumericRangeBlocks(x => x.WithRange(startNumber, maxJourneyId, maxBlockSize));
            }
            throw new Exception("Could not acquire a critical section, aborted task");
        }
    }
    
    // -- Start and Complete --
    // Start() is called before processing begins
    // Complete() is called once processing is finished. You can optionally pass the number of records processed as 
    // an argument
    // -- Data Loaded using Block Data --
    // The start and end numbers of the block are used to retrieve the journeys from the database
    // -- Error handling --
    // All code is wrapped in a try catch block, in the catch Failed(string errorMessage) is called and the exception
    // is not thrown again in order to allow subsequent blocks to execute
    private void ProcessBlock(INumericRangeBlockContext blockContext)
    {
        try
        {
            blockContext.Start();

            var travelDataItems = _travelDataService.GetJourneys(blockContext.NumericRangeBlock.StartNumber, blockContext.NumericRangeBlock.EndNumber);
            var travelInsights = new List<TravelInsight>();
            // my insights processing logic
            //...
            //...
            _travelInsightsService.Add(travelInsights);

            int itemCountProcessed = travelInsights.Count;
            blockContext.Complete(itemCountProcessed);
        }
        catch (Exception ex)
        {
            blockContext.Failed(ex.ToString());
        }
    }
}
```