## Abstract Producer

## Your concrete producer
A concrete producer is implementing the AbstractProducer class. It will have to implement three methods, Startup, QueueWork and WaitForWorkOrCancellation. Startup method is run once, when your producer object gets instantiated, in the thread that is instantiating the object. When Startup method returns, a new thread is created, which will continuosly run the cycle WaitForWorkOrCancellation and then QueueWork.

Both the Startup method and the QueueWork method take a function to queue the work that is passed by the framework and you don't have to worry about. The function is called AddWork, and takes as parameters a cancellation token, and, more importantly, an array of IWorkItems.

```csharp
public class ScheduledProducer : AbstractProducer
{
    private readonly TimeSpan _timespan;
    private readonly Func<CancellationToken, IWorkItem[]> _workFactoryMethod;
    private readonly Func<CancellationToken, IWorkItem[]> _startupMethod;

    public ScheduledProducer(TimeSpan timespan,
        Func<CancellationToken, IWorkItem[]> workFactoryMethod,
        Func<CancellationToken, IWorkItem[]> startupMethod = null)
    {
        _timespan = timespan;
        _workFactoryMethod = workFactoryMethod;
        _startupMethod = startupMethod;
    }

    protected override void Startup(
        Action<IWorkItem[], CancellationToken> addWork, CancellationToken cancellationToken)
    {
        var workBatch = _startupMethod?.Invoke(cancellationToken);

        if (workBatch == null || cancellationToken.IsCancellationRequested)
        {
            return;
        }

        addWork(workBatch, cancellationToken);
    }

    protected override void QueueWork(
        Action<IWorkItem[], CancellationToken> addWork, 
        CancellationToken cancellationToken)
    {
        Console.WriteLine("Producer running...");

        while (true)
        {
            var workBatch = _workFactoryMethod(cancellationToken);

            if (workBatch == null || cancellationToken.IsCancellationRequested)
            {
                break;
            }

            addWork(workBatch, cancellationToken);
        }
    }

    protected override bool WaitForWorkOrCancellation(CancellationToken cancellationToken)
    {
        return cancellationToken.WaitHandle.WaitOne(_timespan);
    }
}
```