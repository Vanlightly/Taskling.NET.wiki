## Summary
The CriticalSectionContext handles the starting and relinquishing of a critical section. It implements IDisposable and also implements a finalizer in order to guarantee the relinquishing of the critical section.

Currently, one job has one critical section - they are global within one job and its instances. Later we may add a named critical section for more fine grained control.

When instances are considered dead they automatically relinquish their critical section if they have one. This prevents dead instances from blocking future instances.

When multiple instances of a job attempt to acquire a critical section, the first instance to make the request is granted it and the other requests are queued. These queued requests are granted in order of First In First Out (FIFO). While in the queue, if a job instance times out waiting for its critical section, the request is eliminated from the queue. If a job instance dies or fails while its request is queued then the request remains in the queue but is overridden once the instance's death/failure has been detected.

## Methods
### bool TryStart()
Up to three attempts to acquire the critical section are made, with 30 seconds between each attempt. Once all attempts have been exhausted without being granted the critical section, it returns false. To specify a different attempt count and interval use bool TryStart(TimeSpan retryInterval, int numberOfAttempts).

### bool TryStart(TimeSpan retryInterval, int numberOfAttempts)
This allows for multiple attempts with an interval in between each attempt. Once all attempts have been exhausted without being granted the critical section it returns false.