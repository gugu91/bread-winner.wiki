## Installing

To install, you can use the related nuget package.
```powershell
Install-Package BreadWinner
```
## Setup

Setup is pretty easy providing that:
* you have created the concrete classes implementing the required interfaces (see [work items][workItems] and [work item factory interface][iWorkItemFactory])
* you have a cancellation token that will be cancelled when closing your application or when needed. The entire lifecycle of the workers is managed through the cancellation token, so beware that when a cancellation is requested on the passed token, the pool will stop. You can configure the amount of time that will be waited before forcing the pool to stop (see [configuration][configuration])

Everything is managed through the worker pool builder, which will allow you to configure a worker pool with one or more producers, a fixed number of consumers and possibly a set of standalone scheduled jobs.

```csharp
public void StartBreadWinner(
    Timespan producerCheckSchedule,
    IWorkItemFactory workFactory,
    int numberOfConsumers)
{
    var workerPoolBuilder = new WorkerPoolBuilder()
        .WithScheduledProducer(producerCheckSchedule, workFactory)
        .WithNConsumers(numberOfConsumers);

    var workerPool = workerPoolBuilder.Build();
    workerPool.Start(cancellationToken);
}
```
The example above use the baked in scheduled producer. Breadwinner also exposes an Abstract Producer that you can extend if you have needs that cannot be met by a time schedule.

Breadwinner starts jobs in order of registration, so make sure to register producers first. This is especially necessary if you are planning to use [blocking startup work items][startupBarrier].

[configuration]: https://github.com/gugu91/bread-winner/wiki/Configuration
[workItems]: https://github.com/gugu91/bread-winner/wiki/Work-Items
[iWorkItemFactory]: https://github.com/gugu91/bread-winner/wiki/Work-Item-Factory
[startupBarrier]: https://github.com/gugu91/bread-winner/wiki/Blocking-Startup-Work-Items