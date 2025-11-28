More details can be found in the `PlatformManager` JavaDoc.  

Most of it is not relevant for regular users, but if you want to **create platforms or add new versions via the API**, for example, make sure to take a look.

## Get All Platforms

```java
List<Platform> platforms = CloudAPI.getInstance().getPlatformManager().getPlatforms();
```

## Get a Platform by Name

```java
Platform paper = CloudAPI.getInstance().getPlatformManager().getPlatform("Paper");
```
