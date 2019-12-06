### Aysteria SkyBlock API Usage

Setup:

1. Import AysteriaSkyBlock.jar to your project's libraries

## Setting up

```java
package me.trent.example;

import me.trent.skyblock.API.SkyBlockAPI;
import me.trent.skyblock.island.Island;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

public class Main extends JavaPlugin {

    private SkyBlockAPI skyBlockAPI;

    public void onEnable(){
        skyBlockAPI = new SkyBlockAPI();
    }
    
    public Island getIslandFromPlayer(Player player){
        return getSkyBlockAPI().getIslandUtils().getIsland(player.getUniqueId());
    }

    public void onDisable(){

    }

    public SkyBlockAPI getSkyBlockAPI() {
        return skyBlockAPI;
    }
}
```

## API Classes

![](https://gyazo.com/2d69a420e129ae81d5745a3afac14e1a)


## Island Utils

```java
SkyBlockAPI.getIslandUtils()
```
