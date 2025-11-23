This page shows you the minimum steps to get started with the potatocloud API.

_**The documentation does not cover every API feature, so feel free to explore the API yourself!**_

## 1. Add the Dependency

Make sure to add the potatocloud API to your project:

See the [Dependency page](https://github.com/potatocloudmc/potatocloud/wiki/02%E2%80%90API-Dependency) for Maven and Gradle instructions

## 2. Get the API Instance

All API interactions start by getting the instance:

```java
CloudAPI api = CloudAPI.getInstance();
```
This gives access to all managers: ServiceGroupManager, ServiceManager, PlatformManager, EventManager, CloudPlayerManager.

## 3. Next Steps
After getting the instance, you can start using the API. Detailed usage examples can be found here:
- [Service Groups](https://github.com/potatocloudmc/potatocloud/wiki/03%E2%80%90Service%E2%80%90Groups)
- [Services](https://github.com/potatocloudmc/potatocloud/wiki/04%E2%80%90Services)
- [Properties](https://github.com/potatocloudmc/potatocloud/wiki/05%E2%80%90Properties#custom-properties)
- [Platforms](https://github.com/potatocloudmc/potatocloud/wiki/06%E2%80%90Platforms)
- [Events](https://github.com/potatocloudmc/potatocloud/wiki/07%E2%80%90Events)
- [Cloud Players](https://github.com/potatocloudmc/potatocloud/wiki/API-Dependency)