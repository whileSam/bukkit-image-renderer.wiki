# Commands and Events
## Using the <em>/renderimage</em> command
All images rendered with the <strong>/renderimage</strong> command must be located in <strong>/plugins/ImageRenderer/img/</strong> folder.<br>
The command syntax is relatively simple.
The most basic valid input is:<br><br>
`/ri <image>`<br><br>
When you wish to render the image at a specific coordinate, rather than the player location, you may enter:<br><br>
`/ri <image> <x> <y> <z>`<br><br>
When the image should be rotated you can append as much rotation arguments as you desire.<br><br>
<strong>Note: The provided rotation arguments are calculated in local space</strong><br><br>
Rotation arguments consist of two parts: The axis and the angle in degrees. <br>Both parts are written <strong>together</strong>.<br><br>
<strong>Note: Order of rotation arguments matters when a specific result is desired! (<em>x30 y90<em> is other than <em>y90 x30</em>)</strong>

### Examples
`/ri image1.jpg`<br>
`/ri image2.png 103 70 21`<br>
`/ri image3.bmp 113 67 -16 x90 y45 z-90 y30`<br>

## The <em>ImageRenderingEvent</em>
The ImageRenderingEvent is fired whenever an image gets drawn. It can be cancelled using 

```java
event.setCancelled(true);
```

<br>
The according ImageRenderer can be obtained by

```java
event.getRenderer();
```