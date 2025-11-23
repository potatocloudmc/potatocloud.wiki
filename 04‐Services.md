## Get a Service

```java
Service service = CloudAPI.getInstance().getServiceManager().getService("Lobby-1");
```


## Start Services

```java
// Start a single service in a group
CloudAPI.getInstance().getServiceManager().startService("Lobby");

// Start multiple services
CloudAPI.getInstance().getServiceManager().startServices("Lobby", 3);
```

## Shutdown a Service

```java
service.shutdown();
```

## Edit a Service

```java
service.setMaxPlayers(50);
service.update(); // save changes
```

## Execute a Command on the Service

```java
service.executeCommand("say Hello World");
```

## Get all Services

```java
List<Service> allServices = CloudAPI.getInstance().getServiceManager().getAllServices();
```

## Get online Services

```java
List<Service> onlineServices = CloudAPI.getInstance().getServiceManager().getOnlineServices();
```

## Get Services of a Group

```java
// All Services
List<Service> allServicesOfGroup = CloudAPI.getInstance().getServiceManager().getAllServices("Lobby");

// Only Online Services
List<Service> onlineServicesOfGroup = CloudAPI.getInstance().getServiceManager().getOnlineServices("Lobby");
```

## Get Players on a Service

```java
Set<CloudPlayer> players = service.getOnlinePlayers();
int playerCount = service.getOnlinePlayerCount();

// If a service has reached its max players
boolean isFull = service.isFull();
```

## Get the Current Service (from a plugin)

```java
Service current = CloudAPI.getInstance().getServiceManager().getCurrentService();
```

## Get Service Info (Example: More can be found in the API)

```java
String name = service.getName();
int id = service.getServiceId();
ServiceStatus status = service.getStatus();
ServiceGroup group = service.getServiceGroup();
int port = service.getPort();
long uptime = service.getUptime();
```

## Copy Services files to a template

```java
service.copy("Lobby"); // without filter
service.copy("Lobby", "/world"); // with filter, will only copy the world folder to the template in this case
```
