## Register an Event Listener

```java
CloudAPI.getInstance().getEventManager().on(ServiceStoppedEvent.class, event -> {
    System.out.println("Service stopped: " + event.getServiceName());
});
```

## Call an Event Locally

```java
MyCustomEvent event = new MyCustomEvent("example");
CloudAPI.getInstance().getEventManager().callLocal(event);
```
Only triggers the event on the current API instance.

## Call an Event Globally

```java
MyCustomEvent event = new MyCustomEvent("example");
CloudAPI.getInstance().getEventManager().call(event);
```
Triggers the event on all API instances.