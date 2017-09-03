The first thing you will need is to create a Work Item that will have implement the IWorkItem interface. They can be viewed as unit of work to do. Work items will be queued by the producer and consumed by the consumers.

```csharp
public interface IWorkItem
{
    string Id { get; }

    void Do(CancellationToken cancellationToken);

    WorkItemStatus WorkItemStatus { get; }
}
```

## Batches

The framework also provide an abstract class that introduces the concept of a batch. You can inherit this class if you have work that can be initially split and run in parallel but needs to be some degree of synchronization at the end.

```csharp
public class YourBatchedWorkItem : AbstractBatchedWorkItem
{
    public YourBatchedWorkItem(
        string id, WorkBatch workBatch, CancellationToken cancellationToken) 
        : base(id, workBatch, cancellationToken)
    {
    }

    protected override void DoAlways(CancellationToken cancellationToken)
    {
       // Do in every work item of the batch
    }

    protected override void DoFinally(CancellationToken cancellationToken)
    {
        // Do in the last work item only
        // (every other element is guranteed to be finished)
    }
}
```

## Error handling