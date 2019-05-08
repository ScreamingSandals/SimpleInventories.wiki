# SimpleGuiFormat

## What is SimpleGuiFormat?
SimpleGuiFormat is library for generating gui menu in spigot plugin, example for shops, but it could be used for anything!

## How to use?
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
     <version>SELECTED_VERSION</version> <!-- current version is: 0.0.4 -->
     <scope>compile</scope>
   </dependency>
   ```
1. Use it
   ```java
   ...

   Bukkit.getServer().getPluginManager().registerEvents(new InventoryListener(), plugin); // for all guis

   ...

   SimpleGuiFormat format = new SimpleGuiFormat("My gui", backItem, pageBackItem, pageForwardItem, cosmeticItem);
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

## Plugins using this library
1. [BedWars](https://www.spigotmc.org/resources/bedwars-rewritten.63714/) - since 0.1.0
1. [ZombieApocalypse](https://www.spigotmc.org/resources/zombieapocalypse.34779/) - since 2.0.4