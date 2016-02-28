This page explains the settings available in the Save Dialog. Depending on the save type selected, different things are shown

### Current Position
During the animation the current position is shown with a filled circle with the selected color and the selected diameter. The effect can be seen [in this image](https://raw.githubusercontent.com/DAccord/Route-Visualizer/master/Route%20Visualizer/Help/Images/Animation_infinite.gif). The current position is shown in red there.

### Image Size
Here you can select the image size. Choose either "Height" or "Width" and enter a value. The second image size will be chosen in a way to retain the correct image proportions. Set this value to zero, to use the original image size.

### Output
#### Always Background/Background Once
For the animation single images are created. Using these two points, wheter the background should be drawn everytime or just once. In the second case, the background gets drawn separately. The single images with the route have a transparent background, so that they can overlay the background.

#### Output Format
Select the image format here.

#### Path
The save path for the image(s).

### Step Size
The smaller this value, the more images are created for the animation. Using a step size of 1, every image is used for the animation. With a step size of 2 only every second image is used. A low step size leads to a smooth animation, using a too high step size gives choppy animations.

### Delay Time
In the animation every image is shown for this time. The value is in milli seconds.

### Loops
In GIF animations it is saved how often the animation should be repeated. Set this value to zero to loop infinitely.

### Animation Type
This point only has an effect when more than one route is drawn in the animation. Sample images for all three types can be found [here](https://github.com/DAccord/Route-Visualizer/wiki/Samples#gifs-with-multiple-routes).

#### Route after route. Hold finished routes.
Route A gets drawn first, route B second, then Route C, ... Route A stays visible when Route B is drawn. Route A and B are still visible while drawing route C ...

#### Route after route. Do not hold finished routes.
Route A gets drawn first, route B second, then Route C, ... Route A does not stay visible when Route B is drawn. Route A and B are not visible while drawing route C ...

#### Plot all routes together
All routes are drawn at the same time.