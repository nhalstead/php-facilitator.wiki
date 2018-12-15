In the `WebhookCoordinator` class you will find that it contains all of the parts to make an Event Queue. The event queue is to store a list of request to make at a latter time and fire all of them all at one time in order of when they were added.

## How to use the Event Queue
To use the event Queue simply create a new instance of the `WebhookCoordinator` and call `$queue->addEvent(EventImp $e);` to add to the stack, `$queue` being the instance of the class. Then to send whatever is in the Event Stack simply call `$queue->sendEvents();`.

## More Info
When using `->addEvent(EventImp $e);` it has a type hint of `EventImp` that is an interface that can be implemented to make your own events. Please read the docs related to making your own Events before _just_ implementing the `EventImp` interface.