# `render`
This callback is used for handle item generation from groovy file. Can be used with single item or with all items. These callbacks are called while GenerateItemEvent is called.

```groovy
inventory {
   render {
     player.sendMessage 'This message you will see when any item is generated!'
   }

   item ('STONE')
   item ('GRAVEL') {
     render {
       player.sendMessage 'This message you will see just when this specific gravel is rendered'
     }
   }
}


```