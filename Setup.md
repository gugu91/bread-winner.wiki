Setup is pretty easy providing that:
* you have created the concrete classes implementing the required interfaces (see [work items][workItems] and [producers][producers])
* you have a cancellation token that will be cancelled when closing your application or when needed. The entire lifecycle of the workers is managed through the cancellation token, so beware that when a cancellation is requested on the passed token, the pool will stop. You can configure the amount of time that will be waited before forcing the pool to stop (see [configuration][configuration])

```csharp

IWorkerFactory factory = new WorkerFactory();

IWorker producer = factory.CreateProducer(yourConcreteProducerFactoryMethod)

IWorker consumers = factory.CreateConsumers(numberOfConcurrentConsumers);

IWorkerPool workerPool = factory.CreatePool();
workerPool.Add(producer);
workerPool.Add(consumers);

workerPool.Start(yourCancellationToken);

```

## Using Bread Winner in Owin

[configuration]: https://github.com/gugu91/bread-winner/wiki/Configuration
[workItems]: https://github.com/gugu91/bread-winner/wiki/Work-Items