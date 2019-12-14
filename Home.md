# SimpleGuiFormat

## What is SimpleGuiFormat?
SimpleGuiFormat is library for generating gui menu in spigot plugin, example for shops, but it could be used for anything!

## For Server Owner
### [Example format](https://github.com/Misat11/SimpleGuiFormat/wiki/YAML-format)

### Variables: 
* [absolute](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-absolute)
* [animation](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-animation)
* [clone](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-clone)
* [clone-method](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-clone-method)
* [column](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-column)
* [conditions](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-conditions)
* [define](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-define)
* [disabled](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-disabled)
* [id](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-id)
* [include](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-include)
* [insert](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-insert)
* [items](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-items)
* [linebreak](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-linebreak)
* [pagebreak](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-pagebreak)
* [price](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-price)
* [price-type](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-price-type)
* [properties](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-properties)
* [row](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-row)
* [skip](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-skip)
* [times](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-times)
* [times-methods](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-times-methods)
* [stack](https://github.com/Misat11/SimpleGuiFormat/wiki/Variable:-stack)
* [visible](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-visible)
* [write](https://github.com/ScreamingSandals/SimpleGuiFormat/wiki/Variable:-write)

### Plugins using this library
1. [BedWars](https://www.spigotmc.org/resources/bedwars-rewritten.63714/) - since 0.1.0
1. [ZombieApocalypse](https://www.spigotmc.org/resources/zombieapocalypse.34779/) - since 2.0.4 (now have deprecated version)

## For Plugin Developers

1. Import maven repository
   ```xml
   <repository>
     <id>mtorus-repo</id>
     <url>https://jenkins.mtorus.cz/plugin/repository/everything/</url>
   </repository>
   ```
1. Include dependency
   ```xml
   <dependency>
     <groupId>misat11.lib.sgui</groupId>
     <artifactId>SimpleGuiFormat</artifactId>
     <version>SELECTED_VERSION</version> <!-- current version is: 0.0.10-snap5 -->
     <scope>compile</scope>
   </dependency>
   ```
1. Use it
   ```java
   ...

   Bukkit.getServer().getPluginManager().registerEvents(new InventoryListener(), plugin); // for all guis

   ...
   Options options = new Options();
   options.setPrefix("My gui");
   options.setBackItem(backItem);
   options.setPageBackItem(pageBackItem);
   options.setForwardItem(pageForwardItem);
   options.setCosmeticItem(cosmeticItem);

   // and more and more options you can set here

   SimpleGuiFormat format = new SimpleGuiFormat(options); # create new format with options
   format.load(plugin.getDataFolder(), "gui.yml"); // load yml file

   // here you can modify 

   Bukkit.getServer().getPluginManager().registerEvents(new MyGuiListener(format), plugin); // create your listener for one inventory or for more inventories, it depends on you

   format.generateData(); // generate data after all listeners are registered and format is completely set

   // here you cannot modify format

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
                   <pattern>misat11.lib</pattern>
                   <shadedPattern>${project.groupId}.lib</shadedPattern>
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