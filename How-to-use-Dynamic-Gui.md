# How to use Dynamic Gui

1. Register listener for your plugin, not for each creator like StaticInventoryListener!
   ```java
   ...

   Bukkit.getServer().getPluginManager().registerEvents(new DynamicInventoryListener(), plugin);

   ...
   ```
1. Create new SimpleGuiFormat. 
   ```java
   ...

   SimpleGuiFormat format = new SimpleGuiFormat(data);

   format.generateData(); // Generate data for inventory
   
   ...
   ```
1. Now you need to create DynamicGuiCreator, this gui needs nameOfYourInventory (for example "BedWars"), format that you created in previous step and for items: backItem, pageBackItem, pageForwardItem and cosmeticItem
   ```java
   ...

   DynamicGuiCreator creator = new DynamicGuiCreator(nameOfYourInventory, format, backItem, pageBackItem, pageForwardItem, cosmeticItem);

   ...
   ```
1. Next you need to register you own listener with 3 events
   ```java
   public class MyListener implements Listener {
     private SimpleGuiFormat format;

     public MyListener(SimpleGuiFormat format) {
       this.format = format;
     }

     @EventHandler
     public void onGeneratingItem(GenerateItemEvent event) {
       if (event.getFormat() != format) {
         return; // you should check if the format is yours
       }
       
       // Here you can update item
     }

     @EventHandler
     public void onPreAction(PreActionEvent event) {
       if (event.getFormat() != format) {
         return; // you should check if the format is yours
       }

       if (event.isCancelled()) {
         return; // you should stop working when event is cancelled
       }

       // here you should check that player has permissions for this inventory, if not, you should cancel this event
     }

     @EventHandler
     public void onPostAction(PostActionEvent event) {
       if (event.getFormat() != format) {
         return; // you should check if the format is yours
       }

       if (event.isCancelled()) {
         return; // you should stop working when event is cancelled
       }

       // here you should make do some stuff when player clicks to item

     }

   }
   ```

   ```java
   ...

   MyListener myListener = new MyListener(format);
   Bukkit.getServer().getPluginManager().registerEvents(myListener, plugin);

   ...
   ```
1. Then you could prepare inventories
   ```java
   ...

   creator.prepare();

   ... 
   ```
1. Now you can open inventory for player
   ```java
   ...

   creator.openForPlayer(player); // get main inventory

   ...
   ```

### Final code:
```java
...

// onEnable
Bukkit.getServer().getPluginManager().registerEvents(new DynamicInventoryListener(), plugin);

// somewhere when you want to create new inventory gui
SimpleGuiFormat format = new SimpleGuiFormat(data);
format.generateData();

DynamicGuiCreator creator = new DynamicGuiCreator(nameOfYourInventory, format, backItem, pageBackItem, pageForwardItem, cosmeticItem);

MyListener myListener = new MyListener(format);
Bukkit.getServer().getPluginManager().registerEvents(myListener, plugin);

creator.prepare(); 

...
```