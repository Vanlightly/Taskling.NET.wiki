Each Taskling task has various configuration values that can be set. Taskling offers a configuration interface that must be implemented by the developer. In this implementation the developer can integrate Taskling with their configuration system. It is recommended to store the configuration values in your configuration system so that you can make real-time changes to how Taskling behaves, such as changing concurrency limits, block count limits etc.

Each task is identified by the name of the application and the name of the task. The interface has a single method to be implemented.

    public interface IConfigurationReader
    {
        string GetTaskConfigurationString(string applicationName, string taskName);
    }

The implementation of this interface is passed as the first parameter to the ITasklingCLient implementation.

    var configuration = new MyConfigImplementation();
    var tasklingClient = new TasklingClient(configuration);

The configuration string is a series of key and value pairs in the format **KEY[value]**. Most settings have a default value which may be suitable for you. At a minimum you must provide the connection string to the SQL Server instance that hosts the Taskling tables.

Example with just the connection string

_DB[Server=MyServer;Database=MyDatabase;User Id=MyUser;Password=MyPassword;]_

If you want to override the defaults you can just override the indivudal settings that you want. If for example you want a concurrency limit of 1

_DB[Server=MyServer;Database=MyDatabase;User Id=MyUser;Password=MyPassword;] CON[1]_

If you want everything explicit

_DB[Server=MyServer;Database=MyDatabase;User Id=MyUser;Password=MyPassword;] TO[60] E[true] CON[1] KPLT[2] KPDT[40] MCI[1] KA[true] KAINT[1] KADT[10] TPDT[0] RPC_FAIL[true] RPC_FAIL_MTS[120] RPC_FAIL_RTYL[3] RPC_DEAD[true] RPC_DEAD_MTS[120] RPC_DEAD_RTYL[3] MXBL[10]_

## Settings Guide
* **DB** - Database - (Required) The SQL Server database connection string
* **TO** - DB Timeout Seconds - (Default: 120)  The query timeout in seconds
* **E** - Enabled - (Default: True) Is the job enabled. If disabled it will not run but log a warning
* **CON** - ConcurrencyLimit - (Default: -1) What is the maximum number of instances that can run concurrently -1 means No Limit

###Data Cleaning
* **KPLT**  Keep List Items For Days - (Default: 14)   How many days of ListBlockItem data should be maintained
* **KPDT**  Keep General Data For Days - (Default: 40)   How many days of non ListBlockItem data should be maintained
* **MCI**   Minimum Clean Up Interval Hours - (Default: 1)    How often should the data clean up query be run. Taskling deletes old data when it starts. This avoids the need to set up data cleaning jobs
      
###Dead Task Detection
* **KA** - Uses Keep Alive Mode - (Default: true) If True then Taskling sends a pertiodic Keep Alive to show it is active
    * If False then it used the TimePeriodDeathThresholdMinutes value. When the number of minutes since the start of the task has exceeded this value then the task is assumed to be dead.
* **KAINT** - Keep Alive Interval Minutes - (Default: 1)    If using KeepAliveMode, how often is the Keep Alive sent
* **KADT** - Keep Alive Death Threshold Minutes - (Default: 10)   If using KeepAliveMode, How many minutes since the last Keep Alive should pass before we treat the task as dead
* **TPDT** - Time Period Death Threshold Minutes - (Default: 0)    Default is 0 because Keep Alive is used by default. If NOT using KeepAliveMode, how many minutes should pass since the task started for it to be treated as dead
      
###Reprocessing Failed Tasks
* **RPC_FAIL** - Reprocess Failed Tasks - (Default: false)  Should failed tasks be reprocessed
* **RPC_FAIL_MTS** -  Reprocess Failed Tasks Minutes - (Default: 0) How many minutes into the past should Taskling look for failed tasks. Consider the frequency of the task
* **RPC_FAIL_RTYL** - Reprocess Failed Tasks Retry Limit - (Default: 0) How many attempts to reprocess failed tasks should be made
      
### Reprocessing Dead Tasks
* **RPC_DEAD** - Reprocess Dead Tasks - (Default: false)  Should dead tasks be reprocessed
* **RPC_DEAD_MTS** - Reprocess Dead Tasks Minutes - (Default: 0) How many minutes into the past should Taskling look for dead tasks. Consider the frequency of the task
* **RPC_DEAD_RTYL** - Reprocess Dead Tasks RetryLimit - (Default: 0) How many attempts to reprocess dead tasks should be made
      
###Blocks
* **MXBL** -  MaxBlocksToGenerate - (Default: 10000)  The maximum number of blocks a single task instance can generate. 
DANGER: If you use list blocks and pass a list with more elements than Taskling can put into blocks (taking into account the block size and maximum number of blocks) then you can lose data if you do not do it by design.

## Overriding Configuration
You can also override some of the configured values in code

    return taskExecutionContext.GetDateRangeBlocks(x => x.WithRange(startDate, endDate, TimeSpan.FromMinutes(30))
        .OverrideConfiguration()
        .ReprocessDeadTasks(TimeSpan.FromHours(6), 3)
        .ReprocessFailedTasks(TimeSpan.FromHours(6), 3)
        .MaximumBlocksToGenerate(10));