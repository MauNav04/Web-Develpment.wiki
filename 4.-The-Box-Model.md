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
 
## Display
It has a lot of different values. We are going to focuse on three of them to start:
* Inline: Elements that meet this property are hard to edit acording to width/height/padding/margin.
Things like width and height won't do anything.
Margin and padding will create an effect but will only affect other elements in the same line than the one that's being edited. Elements located above or below that element will be overlaped by the space of it.

* Block: Block elements respect all the parameters width/height/padding/margin.


* Inline-Block: It works as the inline display but respecting the width/height/padding/margin values.

## More CSS units
**Absolute units:** Pixels (px) is the most used one, there are others...


**Relative units:**
* Percentages: sometimes are relative to its pared and other times it's a values from the element itself.
Properties as width will be relative to the width of the parent element.
Other propertres as inline-height will be based on the font-size of the element itself.
* Ems: the basic concept of this unit is that it is relative to the font-size of the parent element.
If we have an **article** and inside it we have an **h2** and the font-size of the article is set to 30px and the font-size of the h2 is 2em, then the font-size of the h2 will be of 60px.
This unit can also be used for "margin", "padding" and other properties, but for these other properties, the value will be relative to the font-size of the element itself.
* Rems: very similar to ems, but instead on referencing the font-size of the parent element, it is based on the root element font-size (i.e the html element). So this is a scale for all the document and everything will change based on a single metric standard. 
Note: ems and rems are often used together, ems are used mor for reusable components.