## Custom input display skins
Input display skins are all in the `controllerskins` folder. Skin names (as you see them in the skin selection drop down) are the names of the folders directly in the `controllerskins` folder.

### Making my own skin
To create a custom skin, you can start by copying one of the existing skin folders in the "controllerskins" folder. Then, you can replace the image in that folder with your own image. If you want to change the layout of the buttons, you can edit the "skin.txt" file in the folder. This file contains information about where the different button sprites are located in the image and their position on the screen.

The "skin.txt" file is divided into several sections, each representing a different button or part of the controller. Each section starts with the name of the button or part, followed by information about the location of the sprite in the image and the position on the screen.

For example:
```yaml
# Base controller image
base: 0, 0, 0, 0, 800, 558
```

This is the section for the base controller image, it specifies that the base controller should be drawn at position (0,0) on the screen, and the sprite is located at (0,0) in the image, with a width of 800 pixels and a height of 558 pixels.

It's important to note that the image that the skin.txt file refers to should be in the same folder as the .png and the image should be in png format.

It's also important to mention that the positions of the sprites are specified in the skin.txt file are relative to the top left corner of the image, and the positions on the screen are specified in pixels.

Example `skin.txt` looks like this: 
```yaml
# Add in numbers following the structure below.
# Name: drawX, drawY, spriteX, spriteY, spriteWidth, spriteHeight

# Base controller image
base: 0, 0, 0, 0, 800, 558

# Analog sticks
r3: 469, 328, 106, 627, 105, 105
r3Press: 469, 328, 0, 627, 105, 105
l3: 210, 328, 106, 627, 105, 105
l3Press: 210, 328, 0, 627, 105, 105

# Add pitch that should be used for the analog stick.
analogPitch: 32

# D-Pad buttons
dpadLeft: 74, 244, 0, 560, 52, 38
dpadRight: 162, 244, 130, 560, 52, 38
dpadDown: 124, 276, 53, 560, 38, 52
dpadUp: 124, 198, 92, 560, 38, 52

# Face buttons
cross: 609, 303, 389, 560, 62, 62
circle: 680, 232, 326, 560, 62, 62
triangle: 609, 161, 263, 560, 62, 62
square: 538, 232, 200, 560, 62, 62

# Pause buttons
select: 291, 252, 460, 561, 38, 20
start: 459, 252, 499, 561, 37, 20

# Shoulder buttons
r1: 596, 73, 458, 654, 89, 27
l1: 99, 73, 458, 654, 89, 27
l2: 99, 0, 460, 586, 86, 65
r2: 599, 0, 460, 586, 86, 65

# Add in name of the image you used. Needs to be in the same folder as the .txt
imageName: skin.png
```
`drawX` and `drawY`: X and Y positions to draw the sprite on screen  
`spriteX` and `spriteY`: X and Y positions for the top left corner where the sprite starts in the png image.  
`spriteWidth` and `spriteHeight`: Width and height in pixels of the sprite in your png image.  