## Get A Property

```java
Property<String> property = holder.getProperty("server_owner");
String serverOwner = property.getValue();
```
`holder` can be a group, service or player

## Set A Property

```java
holder.setProperty(custom, "Player123");
```
This sets the property and overwrites its previous or default value.

Again: `holder` can be a group, service, or player.

## Default Properties
potatocloud has some default properties that work directly with the system.

All default properties are documented in detail in the **`DefaultProperties`** class Javadoc.

```java
// Example default property (more exist in DefaultProperties)
Property<String> gameState = DefaultProperties.GAME_STATE;
```


## Custom Properties

```java
Property<String> custom = Property.ofString("server_owner", "me");
```
Custom Properties currently support: Strings, Integers and Booleans

