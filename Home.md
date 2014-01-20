roloc v0.2.1

gradient example output:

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

Which would then create an image called image.png with a dimension of 300x200.