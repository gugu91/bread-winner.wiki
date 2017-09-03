The first thing you will need is to create a Work Item that will have implement the IWorkItem interface. They can be viewed as unit of work to do. Work items will be queued by the producer and consumed by the consumers.

## Batches

The framework also provide an abstract class that introduces the concept of a batch. You can inherit this class if you have work that can be initially split and run in parallel but needs to be some degree of synchronization at the end.

```csharp
    public class BatchDummyWorkItem : BatchWorkItem
    {
        public BatchDummyWorkItem(
            int id, WorkBatch workBatch, CancellationToken cancellationToken) 
            : base(id.ToString(), workBatch, cancellationToken)
        {
        }

        protected override void DoAlways(CancellationToken cancellationToken)
        {
            Debug.WriteLine($"Consumer {Thread.CurrentThread.ManagedThreadId} consuming {Id}");

            cancellationToken.WaitHandle.WaitOne(2000);
        }

        protected override void DoAlwaysErrorCallback(Exception exception, CancellationToken cancellationToken)
        {
            throw new NotImplementedException();
        }

        protected override void DoFinally(CancellationToken cancellationToken)
        {
            Debug.WriteLine($"Consumer {Thread.CurrentThread.ManagedThreadId} consuming {Id}, LAST OF THE BATCH");
        }
    }
```

## Error handling