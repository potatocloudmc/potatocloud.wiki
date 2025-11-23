## Get a Service Group

```java
ServiceGroup group = CloudAPI.getInstance().getServiceGroupManager().getServiceGroup("Lobby");
```

## Create a Service Group

```java
CloudAPI.getInstance().getServiceGroupManager().createServiceGroup(
    "Lobby",          // name of the group
    "Paper",          // platform name (e.g., Paper, Purpur)
    "1.21.10",        // platform version
    1,                // min online services (start 1 automatically in this case)
    5,                // max online services
    25,               // max players per service
    2048,             // max memory per service in MB
    true,             // fallback group? (true = used as fallback)
    false,            // is static? (true = server files are always saved)
    1,                // start priority (higher = starts first)
    100               // start percentage (how full must it be to start new)
);
```

## Delete a Service Group

```java
CloudAPI.getInstance().getServiceGroupManager().deleteServiceGroup("Lobby");
```
You can also use a `ServiceGroup` object instead of the name.

## Edit a Service Group

```java
group.setMaxPlayers(25);
group.setFallback(true);
group.update(); // save changes
```

## Get Services and Players in a Group

```java
List<Service> allServices = group.getAllServices();
List<Service> onlineServices = group.getOnlineServices();
int onlineServiceCount = group.getOnlineServiceCount();

Set<CloudPlayer> onlinePlayers = group.getOnlinePlayers();
int playerCount = group.getOnlinePlayerCount();
```

## Properties

`ServiceGroup` implements `PropertyHolder`, so you can use the [Properties API](https://github.com/potatocloudmc/potatocloud/wiki/05%E2%80%90Properties#custom-properties) for players.
