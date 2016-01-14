# Taskling.NET
## What is Taskling.NET?
This library was born out of the need for standardization of batch jobs regarding:
* Activity Logging and Alerts
* Control over the number of multiple concurrent instances of a batch job. For example to limit the number of calls to a REST API. 
* Partitioning of jobs into smaller blocks for memory constrained environments.
* Failure recovery of jobs. When a job fails halfway through processing it is capable of continuing its execution the next time it is run. This prevents double or missed processing.

It is also useful if you have a scheduler with limited or no integration with your batch job. For example a scheduler that simply invokes the job and plays no further role.

It is an API around which you build your batch job.
* It is not a framework
* It doesn't know anything about your source data that you don't tell it. What you tell it about is used for tracking work.
* It is not a persistence layer of any sort.
* It is hosting agnostic. The job could run in a Windows Service, a Web Service, a Job Scheduler etc.

## Activity Logging and Alerts
Jobs register START, CHECKPOINT, ERROR and END events. This information can be consulted by whoever supports the job to see real-time and historical data about the execution of jobs. It can help with troubleshooting incidents or reviewing the performance of jobs over time. Reports could be generated that show the duration of jobs over time. With checkpoints the duration of a specific stage in a job can be measured.

(PLANNED)

Alerts can be generated to warn when a job fails X number of times in a row, or has not run in the last X minutes. If you're scheduler fails then this can be useful to catch those problems.

## Control of the Number of Concurrent Instances
[Limiting Concurrency](https://github.com/Vanlightly/Taskling.NET/wiki/Limiting-Concurrency)
###Singleton Batch Jobs
You wish to control the number of job instances to one at a time because of some kind of shared resource. Two job instances could potentially interfere with each other and it must be guaranteed that only one can execute at a time.

###Concurrent Batch Jobs
There can be multiple reasons to have a batch job have multiple concurrent instances. For example, if a job is executed every 5 minutes and it takes between 2 minutes and 30 minutes depending on server load and external API performance, then multiple jobs can be executing at any time. Or if there is a large volume of data to be processed it can be necessary to have multiple instances process a sub-set of the data concurrently.
However, this can sometimes put load on other areas of the system and having real-time control over the number of concurrent instances can help during heavy load scenarios.

## Work Partitioning
[Work Partitioning](https://github.com/Vanlightly/Taskling.NET/wiki/Work-Partitioning-With-Blocks) is provided in Taskling.NET by  partitioning all work into blocks. The library guarantees that
* There is no overlap of data between two blocks
* Two jobs cannot execute the same block at the same time.

This ensures that no work is duplicated within one job or between multiple jobs.

### Single Block Jobs
When memory is not an issue then only one block is required. This provides the job with the benefit that, no matter how many times the scheduler starts the job, each instance of that job processes a unique set of the data. Twos job instances cannot process the data of another.

A critical section is used during the data identification phase of a batch job. This means that two instances of a job cannot identify the same data as its target data. 

For example, a table of recently made bookings is regularly updated by some ETL. The job runs every 5 minutes and sends out an email notification for each booking. Two job instances could easily see the same data to be processed and send out two notifications. With a cross server critical section, once job instance X enters the data identification phase, job instance Y must wait until job X has finished identifying its data.

### Multiple Block Jobs
Let's say your job needs to process an entire month of data. It needs to manipulate this data in memory but the data is too large. This data can be partitioned according to the size of the data or according to some functional constraint, for example, statistics per day are computed and so partitioning by day is required.

##Failure Recovery
[Failure Recovery](https://github.com/Vanlightly/Taskling.NET/wiki/Failure-Recovery)

When a job instance fails during execution, the job is able continue processing from where it left off, or it can decide to reprocess everything. It is the choice of the programmer.

This means that during periods of instability, jobs can continue to perform their work reliably.
There are two ways that previous failed jobs can be reprocessed; failed jobs inside a time frame can be identified or dead jobs can be identified. 

Dead jobs are those that
* Failed hard and didn't get the chance to update their state first e.g. ThreadAbortException.
* Have blocks that never were executed. The job died before starting the block.

In either case, blocks that were completed are not reprocessed. So if a job had ten blocks, 5 completed successfully, 1 failed and the job died before executing the last 4 then only the 1 failed and 4 not executed blocks would be reprocessed.
