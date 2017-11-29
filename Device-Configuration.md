![Configuration](https://github.com/bkmar1192/DynamicControl/blob/master/wiki_images/1-Configuration.png)

**Save Directory**: Directory where the image files will be saved.

There is one section for the canvas and one for the image.  The canvas is the background and image is the foreground image.  Each section has the following settings (all of these settings can be updated through actions):

**Length/Height in Pixels**:  The initial dimensions of the canvas or image

**Red/Green/Blue**:  The initial color of the image or canvas

**Transparency**:  The initial level of transparency of the image or canvas (0 is fully transparent)

**There are also two other settings for the image**: Grow Up/Down or Grow Left/Right.  These control if the image keeps its original dimensions when it moves or if it is “locked” to its starting position.  

_Example: A scroll bar would use Don’t Grow to keep a single square moving up and down the canvas.  A temperature gauge would use the Grow Up/Down to display a growing bar._