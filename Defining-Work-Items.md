The first thing you will need is to implement the IWorkItem interface in your application (unless you are planning to use standalone scheduled jobs only that not require a producer-consumer/divide&conquer strategy). Work items can be viewed as unit of work to do. They will be queued by the producer and consumed by the consumers.

Your implementation will have a Do method, actually responsible of doing the one piece of the work that has been split by the producer. Below a very simple example:

```csharp
public class DummyWorkItem : IWorkItem
{
    public string Id { get; }

    public DummyWorkItem(string id)
    {
        Id = id;
    }

    public WorkItemResult Do(CancellationToken cancellationToken)
    {
        // Do stuff...

        return new WorkItemResult(WorkStatus.Successful);
    }
}
```

## Error handling

This library makes the assumption that all methods that are run in each and every one of its workers are safe. This includes the Do and DoFinally methods mentioned above. These methods will also have to set the status of the work items to failed, when appropriate, in the exception handling.