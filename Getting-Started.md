
## Installing

To install, you can use the related nuget package.
```powershell
Install-Package BreadWinner
```
## Setup
Setup is pretty easy providing that:
* you have created the concrete classes implementing the required interfaces (see [work items][workItems] and [producers][producers])
* you have a cancellation token that will be cancelled when closing your application or when needed. The entire lifecycle of the workers is managed through the cancellation token, so beware that when a cancellation is requested on the passed token, the pool will stop. You can configure the amount of time that will be waited before forcing the pool to stop, you can find how in the [configuration section](#Configuration)

```csharp

IWorkerFactory factory = new WorkerFactory();

IWorker producer = factory.CreateProducer(yourConcreteProducerFactoryMethod)

IWorker consumers = factory.CreateConsumers(numberOfConcurrentConsumers);

IWorkerPool workerPool = factory.CreatePool();
workerPool.Add(producer);
workerPool.Add(consumers);

workerPool.Start(yourCancellationToken);

```

## <a name="Configuration"></a>Configuration

[workItems]: https://github.com/gugu91/bread-winner/wiki/WorkItems
[producers]: https://github.com/gugu91/bread-winner/wiki/Producers