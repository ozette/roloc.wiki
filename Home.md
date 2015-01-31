roloc v0.4.0

_(NOTE: I am currently working on a much more refined version of this program in my spare time, 'magissa'._
_I look forward to releasing it.)_

# Colors
Default color list: https://raw.github.com/ozette/roloc/master/color.txt
You can add your own color and color values and query and view them in the program.
E.g.:

_> powderblue_

B0E0E6

_> yellowgreen_

9ACD32

_> view_

This last command will display the last processed or queried color in a window. 

_hsv powderblue_

hsv(186, 0.23, 0.90)

_complement powderblue_

E6B6B0

# Arithmetic

Standard color blending

_> powderblue + yellowgreen_

A5D68C


# Gradients
This command will print 10 intermediate colors between _color a_ and _color b_: 

_> **powderblue** to **yellowgreen** 10_

**B0E0E6** _ACDCC8 AADBB9 A8D9AA A6D89B A5D68C A3D47D A1D36E 9FD15F 9DD050 9BCE41_ **9ACD32**


## Example image output:

![gradient](http://i.imgur.com/559y8LG.png)

_> powderblue to yellowgreen 10 img_

Which will create a vertical linear gradient with a dimension of 200x200 by default.
Optional arguments may be:
* h
* width
* height
* filename

E.g. you can create a horizontal linear gradient with a dimension of 200x100 and filename "image.png":

![gradient](http://i.imgur.com/H00AYrJ.png)

_> powderblue to yellow 10 img h 200 100 image.png_

If no custom filename is provided, the created image will be named "gradient.png".
Of course if you do not need every argument you can just do:

_> powderblue to yellow 10 img 300 image.png_

Which would then create a vertical gradient with the name image.png and a dimension of 300x200.

# Currently
* rewriting the view functionality so palettes can be viewed conveniently.
* upcoming patch gets rid of deprecated opengl calls and will make use of the programmable pipeline.