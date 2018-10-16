# Addons
Addons are an important part of the plugin. It allows custom functions to be done with the plugin. The friend can either be offline or online. The component could be used to allow online friends to join each other in minigames or used to display information about both.

## Making the ComponentAddon
Making a component addon is very easy.  
First you just need to make a new class and make sure it implements ComponentAddon.
```java
public class ExampleComponent implements ComponentAddon {

}
```
Next you need to add the unimplemented methods. Some ides allow you to do this with a click of a button. If not just copy the methods below.
```java
public class ExampleComponent implements ComponentAddon {
	@Override
	public boolean checkConditions(Player p, OfflinePlayer friend) {
		return true;
	}

	@Override
	public ItemStack customItem(Player p, OfflinePlayer op) {
		return null;
	}

	@Override
	public void onClick(PixelClickEvent e) {
	}
	
}
```
The first method, `checkConditions()`, is fired whenever the friend gui is loaded. It checks to see if the conditions are met for the component to appear in the options menu. True means it can appear, false means it can't. Make sure to check if the friend is online if it is required to be.  
The next method, `customItem()`, is the item that is used in the options menu. _The `checkConditions()` method will always be true when this is called._ Return the itemstack.  
The finial method is `onClick()`. That method is called when the player clicks the specific option. `e.getFriend()` is how you would get the friend _(OfflinePlayer)_. `e.getWhoClicked()` is how you would get the player _(Player)_.
## Loading the Component
In order to load the component in the `onEnable()` method you would need to put the following:
```java
PixelFriendsAPI papi = new PixelFriendsAPI();
papi.declareAddon(new ExampleComponent());
```
  
After that you are done! The component will now work!