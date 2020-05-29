# SimpleInventories

## What is SimpleInventories?
SimpleInventories is library for generating gui menu in spigot plugin, example for shops, but it could be used for anything!

## For Server Owner
### Example format
* [YAML format](https://github.com/ScreamingSandals/SimpleInventories/wiki/YAML-format)
* [Groovy format](https://github.com/ScreamingSandals/SimpleInventories/wiki/Groovy-format)

### Variables: 
* [absolute](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-absolute)
* [animation](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-animation)
* [clone](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-clone)
* [clone-method](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-clone-method)
* [column](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-column)
* [conditions](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-conditions)
* [define](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-define)
* [disabled](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-disabled)
* [execute](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-execute)
* [id](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-id)
* [include](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-include)
* [insert](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-insert)
* [items](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-items)
* [linebreak](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-linebreak)
* [pagebreak](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-pagebreak)
* [price](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-price)
* [price-type](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-price-type)
* [properties](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-properties)
* [row](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-row)
* [skip](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-skip)
* [times](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-times)
* [times-methods](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-times-methods)
* [stack](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-stack)
* [visible](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-visible)
* [write](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-write)
* All items are in sidebar menu --->

### Plugins using this library
1. [BedWars](https://www.spigotmc.org/resources/bedwars-rewritten.63714/) - since 0.1.0
1. [ZombieApocalypse](https://www.spigotmc.org/resources/zombieapocalypse.34779/) - since 2.0.4 (now have deprecated version)
1. [SimpleInventories](https://ci.screamingsandals.org/job/SimpleInventories/lastSuccessfulBuild/) of course

## For Plugin Developers

1. Import maven repository
   ```xml
   <repository>
     <id>screaming-repo</id>
     <url>https://repo.screamingsandals.org</url>
   </repository>
   ```
1. Include dependency
   ```xml
   <dependency>
     <groupId>org.screamingsandals.simpleinventories</groupId>
     <artifactId>SimpleInventories-Core</artifactId>
     <version>LATEST_VERSION_HERE</version>
     <scope>compile</scope>
   </dependency>
   ```
1. Use it
   ```java
   ...

   InventoryListener.init(this); // for all guis

   ...
   Options options = new Options(this);
   options.setPrefix("My gui");
   options.setBackItem(backItem);
   options.setPageBackItem(pageBackItem);
   options.setForwardItem(pageForwardItem);
   options.setCosmeticItem(cosmeticItem);

   // and more and more options you can set here

   SimpleInventories format = new SimpleInventories(options); // create new format with options
   format.loadFromDataFolder(plugin.getDataFolder(), "gui.yml"); // load yml/groovy file

   // here you can modify 

   Bukkit.getServer().getPluginManager().registerEvents(new MyGuiListener(format), plugin); // create your listener for one inventory or for more inventories, it depends on you

   format.generateData(); // generate data after all listeners are registered and format is completely set

   // here you cannot modify format

   ...
   // somewhere in code you will need a way how to open it
   format.openForPlayer(player);
   ...
   ```
1. Relocate package
   ```xml
   <build>
     <plugins>
       <plugin>
         <groupId>org.apache.maven.plugins</groupId>
         <artifactId>maven-shade-plugin</artifactId>
         <executions>
           <execution>
             <phase>package</phase>
             <goals>
               <goal>shade</goal>
             </goals>
             <configuration>
               <relocations>
                 <relocation>
                   <pattern>org.screamingsandals.simpleinventories</pattern>
                   <shadedPattern>${project.groupId}.si</shadedPattern>
                 </relocation>
               </relocations>
             </configuration>
           </execution>
         </executions>
       </plugin>
     </plugins>
   </build>
   ```
1. Build your plugin and enjoy it

   `mvn install`