
## Installing

To install, you can use the related nuget package.
```powershell
Install-Package BreadWinner -Version 0.5.0
```
## Setup
Setup is pretty easy providing that:
* you have created you own concrete producer class inheriting from abstract producer
* you have a cancellation token that will be cancelled when closing your application or when needed. The entire lifecycle of the workers is managed through the cancellation token, so beware that when a cancellation is requested on the passed token, the pool will stop. You can configure the amount of time that will be waited before forcing the pool to stop, you can find how in the [configuration section](#Configuration)

More on the first point in the [your concrete producer section](#YourConcreteProducer).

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