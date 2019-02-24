
# PTX System: Interactive Drawing

 The PTX system has two aims. First, from it aims at giving a useful description of plain stroke based drawings based on area shape, color and relation between shapes (proximity, composure…). Second, it aims at give a structure that helps using this image to description process in order to create interactive experiences with projection on what you're drawing (wall, paper on table, food, T shirt… you name it).

In this documentation, we'll expect a setup where you have a projector projecting upon a surface, and a webcam pointing in the same direction so your main surface is both projected upon and captured by the webcam.

The library is defined in 5 parts:



*   **The core** is feed a rectangular image. It will analyses it and give you back a list of areas. Each area has a list of all pixels forming its surface, all pixel forming its perimetre, its center (weighted by pixel), color, shape description, relation to other areas and many other things you'll find explicited elsewhere.
*   **Cam + Trapeze** will allow you to use a picture directly from the camera (and help you selecting which section of the camera you want to analyze)
*   **Keystone** has a mirror aim : to allow you to project back what you want to draw on top of what you scanned with the camera. Useful when the camera and video projector is not perfectly aligned. So always.
*   **Configuration Interface** In the best of the world, everything would work out of the box. This one is for all the other cases. It will help you parametrise everything and diagnose when you're having issues.
*   **Template** That's the part of the code that is kept in main, and is of tremendously helpful to handle all of those elements. If the configuration interface is your big brother, that's the mother...

While you might think you only need, the cores, odds are that you'll need the configuration interface, and probably the cam/trapeze and keystone too (unless you use other solution instead of them).

For now, we consider it to be a whole (take one, take all). If the demand emerge, we'll think of separating the modules so that people can use whatever other solution they want.




# Getting Started

We expect you here to aim for the whole shebang: from the paper (camera) to the paper (projector) with a 1:1 scale. For that, you need to to the following step (each describe in its own section) in order. Some of those steps are meant to be automated in later updates.

This code do (should?) work with Processing 3.*. Library wise, you need the official **processing video** library, and deadpixel's **Keystone** library. Both can be directly found from the IDE in "Add Library...".

First, launch a working template, and start the configuration there.

1.  **Mire** First your aim is to be sure you're projecting a rectangle on your projection surface (for now, we'll suppose you project on a table). When not projecting perfectly frontaly, the image is distorted, and we use the mire (in config menu) to help setting up the keystone to get a rectangle.
1.  **Camera** Once you're projecting right, what we want is to select the region of interest (ROI) of the camera (in the config menu).
1.  **Colors** Now that the optical configuration is done, you need to make sure the recognition is OK. This means dealing with signal/noise to get the drawing and not the background, and then selecting the ranges of color you want.
1.  **Have fun** Obviously the most important step, don't mess this one up ;)

Getting a picture of the camera is not always straightforward, especially with the flickering of the video projector. A recommendation is to have a software on the side helping fidgeting with the parameters of your camera. You should get rid of "auto white balance", "auto exposure" and "auto gain" / "auto zoom" if you have them. Basically go manual. Then play with the exposure to have a "decent" picture.

A recommendation of such software on Linux is "Video4Linux" and its control panel.


## Config Menu

When using the library, one key is set to trigger the config menu. In it, you will have three different mode. One will be the Mire, one will be the Camera, and the other is Recognition, which is a whole mode about image recognition.

In this mode, the keys you defined for your projects don't apply anymore, a new set of keys to modify parameters of the program. When making sense, we try to use the **Shift = inverse** paradigm. If **k** move to the left, **K** will move to the right. These parameters are stored as JSON in the *config.JSON* file found in the *data* folder. Some times it might be easier to edit directly this file (either for big modification, or to reset things). 

The main keys to navigate are as follow :

  * Key **F1** = Core mode, where your code will be played and shown
  * Key **F2** = Mire Mode (pressing it again will switch within the two Mire modes)
  * Key **F3** = Camera mode (pressing it again will switch within the two Camera modes)
  * Key **F4** = Recognition mode (pressing it again will switch within the multiple Recognition modes)
  * Key **F6** = testing on an image (the test image should be at "./data/testDrawing.png")
  * Key **F7** = Debugging mode. It displays value and the mode you're in. Pressing it multiple time will vary the kind of information displayed.
  * Key **F8** = Update the camera (without scanning the picture)
  * Key **F9** = Scan the picture saved, without updating the camera.
  * Key **F10** = Complete Scan (update camera, scan drawing)
  * Key **w** = Saving the present configuration in the "./data/config.json" file
  * Key **x** = Loading the configuration from the "./data/config.json" file


## Mire

Your aim here is to transform the actual shape on your screen so that it becomes a rectangle once projected. Click on the 4 corners of the quad displayed and just move each to their associated corner on your projection space (table, wall...).

## Camera

There are two camera mode. One where you see the whole camera, the other when you have only the ROI (Region Of Interest). In this situation, we only want to update the camera, not scan completely (because it would take way more time). So we use the key **F8** and not the key **F10** to update what the camera see.

First of all, you need to select not only the camera you want to use, but its mode (resolution + fps). For that, processing will start by outputting at the beginning of the program all possible camera configuration. At the beginning of each line is a number, the id of the configuration. Open the config.json file, search for "idCam" and replace the value in the JSON with the number of the camera configuration you want.

Now, in the first mode (where you can see the whole camera), click on each corner of the quad (in white) one by one, and move them to fit what part of your camera stream you want to scan. If you need more precision, you can use the **o, k, l, m** keys to move the selected corner one pixel at a time, with your keyboard. You can modify the position of the corners from the second mode two (where you see the projected ROI), which is very practical to check and fine tune your project.

Best would be to draw a grid, scan it, and try to match it with the virtual grid displayed when you're in the second camera mode. It all sounds a bit messy, but once you've done it once it becomes straight forward!


## Colors

Now you should have a "1:1" ratio between the drawing and the projection. It's time to deal with color regognition. What you want here is two main things. Firstly, to manage to isolate the signal (the drawing) from the noise (the background). Secondly, to manage to segregate the colors of your choice.

In this mode, it can be useful to not do a full scan (Key "0") but just an update of the current picture (Key "9"). It can accelerate the setup.

The Recognition mode is separated in 7 mode



1.  **Flash**
 * You can here control how bright will be the flash when you scan.
 * Key **e/E** modify how bright is the top of the flash.
 * Key **r/R** modify how bright is the bottom of the flash.

2.  **ROI**
 * This mode will display again what you're getting from the camera. Similar to the *Camera ROI* mode of the camera display. Nothing much to say or play with here.

3.  **Signal vs Noise**
  * As the title sums it up, here we want to separate signal from noise. We do so by filtering upon both the white-ness and the saturation value. If it's colored and not too close to white, then it's of interest.
  * Key **z/Z** change the threshold for the saturation. Good starting values are around 0.2 and 0.35.
  * Key **a/A** change the threshold for luminance/white-ness. Good starting  values are around 110 and 160.

Pressing both set of keys will update in real-time the output, so you don't hesitate to play with them in order to get the best result. A warning tho: it will only update the image, not redo a whole scan (because that would be too heavy), so once you're done, do a whole scan if needed.

4.  **Color Histogram**
  * Here you want to define the colors you want to have. Right now we're forced to have 4 colors. If you want less, just make an empty interval for one. If you want more... ask us!
  * In this mode you will see three things. A chromatic wheel in the middle. An histograms of frequency of each hue in the drawing. And some intervals of colors. Those are the intervals defining which colors you want. You can see a white cursor on one of the boundaries of the histograms. This will help you defining the intervals of colors you want.
  * Key **q/Q** = moving around the cursor between all the boundaries
  * Key **s/S** = changing the value of the cursor (and hence altering the intervals themselves)

As in previous mode, pressing both set of keys will update in real-time the output. So the same warning apply.

5.  **Area**
  * In this mode, you're not seeing the altered camera pictured anymore, you see how the areas (and their colors) are being displayed. This is what will be used in your project. Nothing to play with here, just a place to be proud of your (hopefully!) magnificent result.

6.  **Contour**
  * Displays the areas all in the same red-ish color, and display their contour in stronger red. It's helpful to check if the contours have been well calculated as well as checking the kind of shape recognized (between DOT, LINE, FILLED and GAP).

## 


# How to code with PTX?

Here we first describe the API, what is meant to be used from the exterior, would that be in the core itself, or through the templates helping making it happen. Then we'll make a list of the main functions present in the library. A more exhaustive description can be (will be…) found in the javadoc once ready!


## API

We consider here that the setup is done, and everything is working properly. If it's the case, you will mainly be using one function: **myPtxInter.getListArea()**. It will return a list of **area** objects. While I invite you to read this simple class, we'll see here its main elements.



*   **int id** is the unique identifiant of the area,
*   **int hue** is a value between 0 and 360, defining the hue of the area,
*   **int colId** is an identifiant corresponding to the interval of color you chose,
*   **vec2i** **center** is a vec2i object, center of the area,
*   **ArrayList<vec2i> posXY** is an arraylist of all the pixels contained in the area,
*   **area_shape myShape** is an enum describing the shape (DOT, LINE, GAP, FILL)
*   **ArrayList< ArrayList<vec2i> > listContour** is, as expected, a list of all the contour (inner or outside) of the area. The first one is the outer contour. The other ones are the holes inside the area. So if there is only one contour, there is no hole in the area.

Somewhere we have the distance between areas and if one is inside another. This will be released in an upcoming update.
