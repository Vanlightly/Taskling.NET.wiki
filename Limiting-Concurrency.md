The number of concurrent jobs is limited by Execution Tokens. When a job starts it requests a token and if a token is available it will be granted the token and the job can commence. If no tokens are available then the request is denied and the job will not be able to start.

You limit the number of concurrent instances by controlling the number of tokens. For a singleton job you will create one token and for a job with a limit of 5 instances you will create 5 tokens.

In the roadmap is an API for token management. Currently it must be scripted using SQL scripts.