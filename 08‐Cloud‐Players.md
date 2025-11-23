## Get a Player

```java
CloudPlayer player = CloudAPI.getInstance().getPlayerManager().getCloudPlayer("Player123");
CloudPlayer playerByUUID = CloudAPI.getInstance().getPlayerManager().getCloudPlayer("58478b10-5c95-482d-803a-565182e9ef4d");
```

## Get online Players on the entire network

```java
Set<CloudPlayer> allOnline = CloudAPI.getInstance().getPlayerManager().getOnlinePlayers();
```

## Connect a Player to a Service

```java
// Using player and service objects
player.connectWithService(lobbyService);

// Using player object and service name
player.connectWithService("Lobby-1");

// Using PlayerManager directly
CloudAPI.getInstance().getPlayerManager().connectPlayerWithService(player, lobbyService);
CloudAPI.getInstance().getPlayerManager().connectPlayerWithService("Player123", "Lobby-1");

```

## Properties

`CloudPlayer` implements `PropertyHolder`, so you can use the [Properties API](https://github.com/potatocloudmc/potatocloud/wiki/05%E2%80%90Properties#custom-properties) for players.