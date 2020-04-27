# API
## Introduction
The image renderer API is designed to be used by other developers. <br>It is easy to understand and easy to implement.<br><br>
For the following code examples, a basic knowledge of Java and the Bukkit/Spigot-API is required.<br><strong>This is no Java-Tutorial!</strong>

## Code examples
### Simple example where the image gets rendered at the player's location.
```java
package your.package.goes.here;

import org.bukkit.Location;
import org.bukkit.entity.Player;
import me.trysam.imagerenderer.api.ParticleImageRenderingAPI;

import java.io.File;
import java.io.IOException;

public class YourClassName {

    YourPlugin plugin;

    public YourClassName(YourPlugin plugin) {
        this.plugin = plugin;
    }

    public void drawImageForPlayer(Player player) {
        //This file can be anywhere, as long as the server has reading permissions on it.
        File imageFile = new File(plugin.getDataFolder(), "image.png");

        //The location can be basically anywhere. Although if its to far away from the player, it's suggested to turn on the far option in the renderImage method.
        Location location = player.getLocation();

        try {
            ParticleImageRenderingAPI renderingAPI = new ParticleImageRenderingAPI(imageFile, location);
            renderingAPI.renderImage(Collections.singletonList(player));
        } catch (IOException ex) {
            System.out.println("Image could not be found!");
            ex.printStackTrace();
        }
    }
}
```

### More complex example involving rotation
```java
package your.package.goes.here;

import org.bukkit.entity.Player;
import org.bukkit.util.Vector;
import me.trysam.imagerenderer.util.Axis;
import me.trysam.imagerenderer.api.ParticleImageRenderingAPI;

import java.io.File;
import java.io.IOException;

public class YourClassName {

    YourPlugin plugin;

    public YourClassName(YourPlugin plugin) {
        this.plugin = plugin;
    }

    public void drawImageForPlayer(Player player) {
        //This file can be anywhere, as long as the server has reading permissions on it.
        File imageFile = new File(plugin.getDataFolder(), "image.png");

        Location location = player.getLocation();

        Vector directionalOffset = location.getDirection();

        //Setting Y element of the vector to 0 causes to only offset the image horizontally.
        directionalOffset.setY(0);

        //The multiplier given determines how far away the image will be rendered from the player
        directionalOffset.multiply(10);

        location.add(directionalOffset);
        

        try {
            ParticleImageRenderingAPI renderingAPI = new ParticleImageRenderingAPI(imageFile, location);

            //First rotate the image to stand vertically, then rotate it on it's local Z-Axis to face the player.
            renderingAPI.rotate(Axis.X, 90).rotate(Axis.Z, location.getYaw());

            renderingAPI.renderImage(Collections.singletonList(player));
        } catch (IOException ex /*will be thrown when the image provided could not be found*/) {
            System.out.println("Image could not be found!");
            ex.printStackTrace();
        }
    }
}
```