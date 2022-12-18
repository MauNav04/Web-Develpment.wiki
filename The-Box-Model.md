## Content Box
This makes reference at a concept that in CSS every elements is treated as a box.
Every elements has a box that manages the content, another for the margins and a different box for the padding.
Starting from the content box, we can change the width and height for this box and is the most internal box we can see.

## Border box
Usually we manage borders in pixels. They are small usually and mostly with the same size all accross the interaction.
We need the three below options in order for the border to be displayed
* border-width
* border-color
* border-style
* box-sizing: border box // this propery adds a border without increasing the size of your content box

*We can style just one side of the border-box if required
There's a shorter version for setting the border properties that is:
border: width - style - color : You can set them all at the same time

border-radius: 10 px // this help to round the corners of the border-box & creating circles 

## Padding 
It is the space between the Content and the Border box
Padding left/right/top/bottom

Shorthand:
* v1: padding: val // the val given will set the padding for all sides of the box
* v2: padding: val // vertical horizontal
* v3: padding: val // top horizontal bottom
* v4: padding: val // top right bottom left

## Margin
It's the space between the border of an element and another element.

It can be set to the four sides of the box as well
 
