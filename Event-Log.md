## What and Where is the Debug/Event Log
If you look in the main file for the `WebhookCoordinator` class you will find an array that is named `$debugLog`, this array will contain all of the events that the main class has encountered, The main events that get logged are the web requests that the class instance makes. Other events such as adding a Request to the queue is not logged as an event.

**Keep in mind that all events are stored in a per-instance and is not stored globally.**

If you use the static function `WebhookCoordinator::sendStat(EventImp $e)` it will return an instance of `WebhookCoordinator` where you can get all of the error events.

## Get the Event Log
To get the event log from the instance you simply call `$queue->debugLog` to get all of the events in an array format, `$queue` being the instance of the class.