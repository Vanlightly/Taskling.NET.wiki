Note that:
- version 1.X is a synchronous API in .NET 3.5
- version 2.X is .NET Standard 2.0/.NET 4.5 that uses async/await on all calls

The code examples show the old synchronous 1.X version.

## Travel Insights Task with List Blocks
This example shows how Taskling is used in a task that generates travel insights about journeys.

Key concepts in this code example are in the comments above each method.

```c#
public class BatchDatesHeader
{
    public DateTime FromDate { get; set; }
    public DateTime ToDate { get; set; }
}

public class Journey
{
    public long JourneyId { get; set; }
    public string DepartureStation { get; set; }
    public string ArrivalStation { get; set; }
    public DateTime TravelDate { get; set; }
    public string PassengerName { get; set; }
}

public class TravelInsightsAnalysisService : ITravelInsightsAnalysisService
{
    private ITasklingClient _tasklingClient;
    private IMyApplicationConfiguration _configuration;
    private IJourneysRepository _travelDataService;
    private INotificationService _notificationService;

    // This example assumes the best practice of using of an IoC Container such as Autofac, Ninject etc, the 
    // ITasklingClient is injected via the constructor
    public TravelInsightsAnalysisService(ITasklingClient tasklingClient,
        IMyApplicationConfiguration configuration,
        IJourneysRepository myTravelDataService,
        INotificationService notificationService)
    {
        _tasklingClient = tasklingClient;
        _configuration = configuration;
        _travelDataService = myTravelDataService;
        _notificationService = notificationService;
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
            var listBlocks = GetListBlocks(taskExecutionContext);
            foreach (var block in listBlocks)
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
    // -- Header --
    // The IListBlockContext can have an optional header that will be applied to all list blocks created by the same invocation of GetListBlocks
    // In this case we store the date range covered by all blocks of this task. We use the header of the previous 
    // task to identify the date range that this task needs to cover
    // -- Load all data into blocks --
    // With range blocks, the data to be processed is retrieved when processing a block. In list blocks, the blocks
    // themselves store all the data items, so we load the data before processing the blocks.
    // An alternative is to store identifiers in the list blocks and then load the data using these identifiers when processing each block.
    private IList<IListBlockContext<Journey, BatchDatesHeader>> GetListBlocks(ITaskExecutionContext taskExecutionContext)
    {
        using (var cs = taskExecutionContext.CreateCriticalSection())
        {
            if (cs.TryStart())
            {
                var startDate = GetDateRangeStartDate(taskExecutionContext);
                var endDate = DateTime.UtcNow;

                var journeys = _travelDataService.GetJourneys(startDate, endDate).ToList();
                var batchHeader = new BatchDatesHeader()
                {
                    FromDate = startDate,
                    ToDate = endDate
                };

                short blockSize = 500;
                return taskExecutionContext.GetListBlocks<Journey, BatchDatesHeader>(x => x.WithPeriodicCommit(journeys, batchHeader, blockSize, BatchSize.Fifty));
            }
            throw new Exception("Could not acquire a critical section, aborted task");
        }
    }

    // Header used to identify the date range to be processed
    // This is just an example, there are many ways to identify the data to be processed
    private DateTime GetDateRangeStartDate(ITaskExecutionContext taskExecutionContext)
    {
        var lastBlock = taskExecutionContext.GetLastListBlock<Journey, BatchDatesHeader>();
        if (lastBlock == null)
            return DateTime.UtcNow.Add(_configuration.FirstRunTimeSpan);
        else
            return lastBlock.Header.ToDate;
    }

    // -- Start and Complete --
    // Start() is called before processing begins
    // Complete() is called once processing is finished. You can optionally pass the number of records processed as 
    // an argument
    // -- ItemStatus.Pending, ItemStatus.Failed --
    // This code will execute for new blocks and old failed blocks alike. You can iterate over and process ALL the 
    // list block items in a block, but if this is a previously failed block and only 1 item failed out of 500, then 
    // you would reprocess 499 items that we previously processed successfully. In this example it would mean 
    // sending out duplicate emails.
    // So we always ask for Failed or Pending items. If it is a new block then all items start as Pending. If it is 
    // a failed block then there could be a mixture of Pending, Complete and Failed. If it is a dead block then 
    // there would be a mixture of Pending and Complete. So requesting Pending and Failed items means regardless of 
    // the block that we only process an item once. Of course if you need to reprocess all then just request ItemStatus.All.
    // -- Error handling --
    // All code is wrapped in a try catch block, in the catch Failed(string errorMessage) is called and the exception
    // is not thrown again in order to allow subsequent blocks to execute
    private void ProcessBlock(IListBlockContext<Journey, BatchDatesHeader> blockContext)
    {
        try
        {
            blockContext.Start();

            foreach (var journeyItem in blockContext.GetItems(ItemStatus.Pending, ItemStatus.Failed))
                ProcessJourney(journeyItem);

            blockContext.Complete();
        }
        catch (Exception ex)
        {
            blockContext.Failed(ex.ToString());
        }
    }

    // -- Error handling --
    // All code is wrapped in a try catch block, in the catch Failed(string errorMessage) is called and the exception
    // is not thrown again in order to allow subsequent list block items to execute
    // -- Discard --
    // Often a data item does not meet a business rule and should be ignored. Taskling allows you to mark items as  discarded
    // Items either get processed successfully, they fail or they get discarded.
    private void ProcessJourney(IListBlockItem<Journey> journeyItem)
    {
        try
        {
            if (journeyItem.Value.DepartureStation.Equals(journeyItem.Value.ArrivalStation))
            {
                journeyItem.Discarded("Discarded due to distance rule");
            }
            else
            {
                var insight = ExtractInsight(journeyItem.Value);
                _notificationService.NotifyUser(insight);
                journeyItem.Completed();
            }
        }
        catch(Exception ex)
        {
            journeyItem.Failed(ex.ToString());
        }
    }

    private TravelInsight ExtractInsight(Journey jounery)
    {
        TravelInsight insight = new TravelInsight();
        //

        return insight;
    }
}
```