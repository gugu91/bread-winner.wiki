The first thing you will need is to implement the IWorkItem interface in your application (unless you are planning to use standalone scheduled jobs only that not require a producer-consumer/divide&conquer strategy). Work items can be viewed as unit of work to do. They will be queued by the producer and consumed by the consumers.

Below a very simple example

```csharp
public class DummyWorkItem : IWorkItem
{
    public static int _seed = 10;

    public static int Seed => Interlocked.Add(ref _seed, 10);

    public string Id { get; }

    public DummyWorkItem(string id)
    {
        Id = id;
    }

    public WorkItemResult Do(CancellationToken cancellationToken)
    {
        FormattedConsole.WriteLine($"Consumer {Thread.CurrentThread.ManagedThreadId} consuming {Id}");

        var rand = new Random(Seed);
        var timeTaken = rand.Next(0, 9);
        cancellationToken.WaitHandle.WaitOne(timeTaken * 1000);

        FormattedConsole.WriteLine($"Consumer {Thread.CurrentThread.ManagedThreadId} consumed {Id}, time taken: {timeTaken}");

        return new WorkItemResult(WorkStatus.Successful);
    }
}
```
Implementations will have to override the Do method, which is actually responsible of doing the work.

## Batches

The framework also provide an abstract class that introduces the concept of a batch. You can inherit this class if you have work that can be initially split and run in parallel but needs to be some degree of synchronization at the end. As you can see, there is not a huge difference with the implemented IWorkItem interface, except that there is a concept of work done in every work item, and work done in the last one (for synchronization). The work is deferred to the last work item executed in the consumers so that no synchronization is needed with the producer, who doesn't need to wait for any batch to be consumed, and can continue to produce, keeping the work queue as busy as possible. Moreover, there is a concept of Id (a unique identifier for every work item), WorkItemStatus, expressing the status of the work item (scheduled, successful or failed) and Result, which will store any result that will be required in the DoFinally.

```csharp
public class YourBatchedWorkItem : AbstractBatchedWorkItem
{
    private readonly CancellationToken _cancellationToken;

    protected WorkBatch Batch { get; }

    public string Id { get; }

    public WorkItemStatus WorkItemStatus { get; protected set; }
    public object Result { get; protected set; }

    public YourBatchedWorkItem(
        string id, WorkBatch workBatch, CancellationToken cancellationToken) 
        : base(id, workBatch, cancellationToken)
    {
        Id = id;
        Batch = batch;
        _cancellationToken = cancellationToken;
    }

    // Executed in every work item of the batch
    protected override void DoAlways(CancellationToken cancellationToken)
    {
        try
        {
            // ...

            WorkItemStatus = WorkItemStatus.Successful;
            Result = someResult;
        } catch(Exception e)
        {
            // ...

            WorkItemStatus = WorkItemStatus.Failed;
            Result = exceptionResult;
        }
       
    }

    // Executed in the last work item only
    // (every other element is guranteed to be finished)
    protected override void DoFinally(CancellationToken cancellationToken)
    {
        try
        {
            // ...

            foreach (var workItem in Batch.CompletedWorkItems)
            {
                if (workItem.WorkItemStatus == WorkItemStatus.Failed)
                {
                    // ...
                }

                // Do something with workItem.Result
            }
        } 
        catch(Exception e)
        {
            // ...
        }
    }
}
```

## Error handling

This library makes the assumption that all methods that are run in each and every one of its workers are safe. This includes the Do, DoAlways and DoFinally methods mentioned above. This methods will also have to set the status of the work items to failed, when appropriate, in the exception handling.