## Control through Execution Tokens
The number of concurrent jobs is limited by Execution Tokens. When a job starts it requests a token and if a token is available it will be granted the token and the job can commence. If no tokens are available then the request is denied and the job will not be able to start.

You limit the number of concurrent instances by controlling the number of tokens. For a singleton job you will create one token and for a job with a limit of 5 instances you will create 5 tokens.

In the roadmap is an API for token management. Currently it must be scripted using SQL scripts.

## Concurrency Control and Dead Instances
Sometimes a job will die suddenly and not get the chance to register its death or return its execution token. In these cases, if we had no mechanism for handling this, following instances would be blocked indefinitely.

To avoid this Taskling.NET provides two ways of detecting dead instances and assigning their tokens to new instances. The approaches are:
* Keep Alives
* Time Period Since Start

### Keep Alive Death Detection
This is described in detail on the [Failure Recovery](https://github.com/Vanlightly/Taskling.NET/wiki/Failure-Recovery#keep-alive-death-detection) page.

When the keep alive time period has passed, the instance is considered dead. When a new instance requests a token, and the token is assigned to a dead instance then this token is reassigned to the instance requesting the token.

### Time Period Since Start Death Detection
This is described in detail on the [Failure Recovery](https://github.com/Vanlightly/Taskling.NET/wiki/Failure-Recovery#time-period-since-start-death-detection) page.
When the time period since the start of the instance has passed, the instance is considered dead. When a new instance requests a token, and the token is assigned to a dead instance then this token is reassigned to the new instance requesting the token.