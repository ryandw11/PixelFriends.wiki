# Pixel Friends API
The API was very important to the plugin from the very beginning. The API is meant to customize the plugin and work as desired.  
## PixelFriendsAPI class
This class contains basic utility methods that help control the plugin.  
Get an instance of the PixelFriendsAPI class by doing  
```java
PixelFriendsAPI pfapi = new PixelFriendsAPI();
```
## Methods
### declareAddon(ComponentAddon ca)
Adds and addon the list of addons. Loads it with the plugin.
### disableTeleport(boolean bool)
Whether or not teleporting is allowed.