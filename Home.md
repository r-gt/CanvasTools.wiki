# Welcome to the cvtools wiki!



## Download
 download cvtools.js, cvtools_source.js or cvtools_essentials.js

## Create a index.html and another js file(main.js for example)
write this in the html file
```
<head>
     </head>
   <body>
<script src="put_here_the_location_of_the_cvtools_file"></script>
<script src="the_example_main.js" ></script>
     </body>
</html>
```
## Preparing the canvas
in all the files you will find
```
var cvheight = 0;
var cvwidth = 0;
var cvborder = 0;
```
cvheight = canvas height
cvwidth = canvas width
cvborder = canvas border width (in pixels and always red)

## Using cvtools

***

box draws a scuare
```
box(posX, posY, endposX, endposY, color, strokeColor, strokeWith)
```
color,strokeColor and strokeWith are optional

***

cls fills the screen with a color
```
cls(color,strokeColor,strokeWidth)
```
all parameters are optional

***

text draws a text
```
text(text,posX,posY,fontSize,font,textColor,strokeColor,strokeWidth)
```
textColor, strokeColor and strokeWidth are optional

***

img draws an image
```
img(imageLocationOrUrl,posX,posY,height,width,strokeColor,strokeWidth)
```
strokeColor and strokeWidth are optional

***

circ draws a circle
```
circ(centerX,centerY,radius,startingAngle,endingAngle,color,strokeColor,strokeWidth)
```
color,strokeColor,strokeWidth are optional