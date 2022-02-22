# EventBus System
_Psyche_ implements a simple EventBus system. An EventBus is a communication model that allows components to communicate with one another by subscribing listeners to the EventBus that may modify an object's state. In our specific implementation, an EventBus may dispatch `Event` objects, which may be modified.

## Listening
Subscribing to an EventBus—hereby referred to as "listening"—is as simple as calling the `listen` function. This function takes a class definition as well as a function as a parameter.

Listening functions as follows:
```haxe
// calls the "listen" function. the first parameter specifies our `Event` type (see the Dispatching section for more information)
eventBus.listen(TitleScreenCreateTestEvent, (event) ->
{
    // the contents of this function are ran whenever TitleScreenCreateTestEvent is dispatched
    trace("[TEST] Hello from EventBus land!");

    // if we'd like to, we could modify a value in this event. let's pretend this event has a field called "enabled"
    event.enabled = false; // now we have set "enabled" to false. this will be promptly reflected by the dispatched instance
});
```

## Dispatching
Dispatching is quite simple as well. All you must provide is an instance of a class that superclasses `Event`, as well as a specification of the `Event`'s type:
```haxe
var myEvent = new TitleScreenCreateTestEvent(); // superclasses Event
// specifies TitleScreenCreateTestEvent, this calls all listeners that are subscribed to TitleScreenCreateTestEvent
Psyche.PEBus.dispatch(myEvent, TitleScreenCreateTestEvent);
// now you can use myEvent elsewhere with any modified value
```

You may only dispatch event instances that superclass `Event`, and you must specify the exact `Event` type you are dispatching, otherwise subscribed listeners will not be notified.