# EventManager
[EventManager](https://github.com/themrsung/Odyssey/blob/master/OdysseyCore/src/main/java/civitas/celestis/event/lifecycle/EventManager.java)
is a first-party module of Odyssey which handles the processing of events.

## Events
[Event](https://github.com/themrsung/Odyssey/blob/master/OdysseyCore/src/main/java/civitas/celestis/event/Event.java)
is a marker interface which makes a class callable to the event manager.

While events can be declared anonymously, no listener would be able to handle that event specifically.
You could make a listener listen to `Event`, but that would result in the listener being called every single time any event is called.

In order to create an event, simply implement the `Event` interface.
There are no required parameters or methods.

    public class MyEvent implements Event {
        // Defining members is optional
    }

## Listeners
[Listener](https://github.com/themrsung/Odyssey/blob/master/OdysseyCore/src/main/java/civitas/celestis/event/Listener.java)
is a marker interface which makes a class registerable to the event manager.

While listeners can be declared anonymously, handler methods within an anonymous class will not be callable by the event manager.

To create a listener, simply implement the `Listener` interface and annotate your handler methods with the `EventHandler` annotation.

    // This needs to be public
    public class MyListener implements Listener {

        // Handler methods must be annotated and be public
        @EventHandler
        public void onMyEvent(@Nonnull MyEvent event) {
            System.out.println("My event was called.");
        }

    }

Don't forget to register your listener.

    // Store a pointer to the listener instance if you plan to unregister it later
    Odyssey.getEventManager().registerListener(new MyListener());

## Calling events
In order to call an event to be handled, simply call `EventManager#call(Event)`.
This will add the event to the event queue, and the dedicated event processing thread will automatically call all registered listeners.

    Odyssey.getEventManager().callEvent(new MyEvent());

## Priorities
All handler methods have a [priority](https://github.com/themrsung/Odyssey/blob/master/OdysseyCore/src/main/java/civitas/celestis/event/EventHandler.java),
 which defaults to `Priority#NORMAL`.

Lower priority handlers are guaranteed to be called earlier than higher priority handlers.
This can be useful to cancel [cancellable](https://github.com/themrsung/Odyssey/blob/master/OdysseyCore/src/main/java/civitas/celestis/event/Cancellable.java)
events before they reach the final handler method.

## Manual controls
The event manager has a dedicated thread for processing events.
Manual control of this thread can be achieved by calling `EventManager#start()` or `EventManager#stop()`.

    Odyssey.getEventManager().start(); // This force starts the event manager
    Odyssey.getEventManager().stop(); // This force stops the event manager

## Credits
Special thanks to Wouter Kistemaker for making his event manager design public.
The architecture of Odyssey's event manager was engineered from Mr. Kistemaker's work.

Original design: [EventManager](https://github.com/wouterkistemaker/EventManager)