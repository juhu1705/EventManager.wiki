This is a short introduction in how to use the EventManager

# Register Event Listener

You have two options on register a Event Listener to the EventManager

## 1. Register a IEventListener

You can register a IEventListener via calling:  
```
EventListener.getInstance().registerListener(Class<? extends eventClass> eventClassO, IEventListener<eventClass> listener);
```  
The first parameter is the Events class you want listen to. This class must extends `de.noisruker.event.events.Event`. If you want to Listen to `TestEvent` you can write:  
```
EventListener.getInstance().registerListener(TestEvent.class, listener -> {
  // Do some stuff here
});
```  

## 2 Register a Class of EventListeners

You also can register a class to the Event listener via
```
EventListener.getInstance().registerEventListeners(Class<eventClass> c, final eventClass classObject);
```
Every Method in this class that has the EventListener annotation will be loaded. To Listen to our `TestEvent` this Class will look like this:  
```
public class TestListener {

  @EventListener
  public static void listenTestEvent(TestEvent event) {
    // Do some stuff here
  }

}
```  

The first argument to give is the class to load the Events from. The second argument is a class instance to use to call the listeners. This can be `null` if and only if all EventListeners are `public` and `static`.

To register the TestListener you can now call:

```
EventListener.getInstance().registerEventListeners(TestClass.class, new TestClass());
``` 
or, due to all EventListeners are `public` and `static`
```
EventListener.getInstance().registerEventListeners(TestClass.class, null);
```

# Trigger an Event

To trigger an Event you at first should create a Event that extends `de.noisruker.event.events.Event`.
Now you can trigger the Event using:
```
EventListener.getInstance().triggerEvent(final eventClass event);
```
This call will then call all EventHandlers and at least return the events result as a `Object` or `null` if no result is set.

# Events Result

You can set a Result for the handled event calling `event.setResult(Object result)`. This result will the be returned by the EventListener to the event thrower. Please note that you should not simply override the result. Please enshure the result is null or handle the results value before overriding it.
