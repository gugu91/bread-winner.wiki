The first thing you will need is to create a Work Item that will have implement the IWorkItem interface. They can be viewed as unit of work to do. Work items will be queued by the producer and consumed by the consumers.

## Batches

The framework also provide an abstract class that introduces the concept of a batch. You can inherit this class if you have work that can be initially split and run in parallel but needs to be some degree of synchronization at the end.

## Error handling