
CSS = Cascading Style Sheets

CSS is written with Rules
Example:
Img {
	Width: 100px;
Height: 200px;
}

CSS plays a crucial role
CSS has A LOT of different properties, there is no need to know all of them. Is part of being a developer doing the actual research.

How to include Style Sheets ? Where to put the CSS code

1- We can add the style to an specific element, we add it as an attribute for an html element using the syntax:
<h1 style=””></h1>
This is not a very recommended approach because one would have set the style for every single element. 

2- We can also have a <style> in the head

3- The BEST approach is to have an external file with a .css extention referenced in the head.
To do this we use the <link> element, and provide the href were the CSS will be found.

if we are using the css file, in the beginning we will notice that we are impacting all the elements of the same type, later on we'll se how to affect some or one of them.

Properties
CSS Syntax
name of the element{
   property ;
}

color: will change the color of the text
backgorund-color: specific to change the bg color
background: we can also change the bg color with this property but this is more powerful than this and we can use it to change some other stuff


Color codifications
There are different color systems
Some editors already provide with a list of named colors that we can use.

But if we want to access any color and have a standard there are to ways to work with colors:
RGB: rgb(255,255,255) the syntax for this sprecific sysyem is rgb() and we have to specify the intensity that we want for warch color channel. 
HEX: #FA2345 this system is based in the hexadecimal notation, this is a great way to name color because we only have to use the # symbol and then avery pair of letters will represent one of the color channels.


CSS TEXT PROPERTIES
*text-aling: we can orient the text contained to a side of the page
* font-wwight: we can use numbers, or we can use the values of normal, bold, lighter, some others. Not all the browsers will be able to display all the types of font weights.
* text-decoration: It covers a lot of things, but for now we will focus on  the underlines or overlines, we can also specify the color of the under or overlines. Also we can cover the style of the decorations.
We can take the decoration off a certain element if we set it as "none"
*line-height: covers the spacing between the lines of text
*letter-spacing: space between letters


> font-size: the objective is pretty straightforward but it gets tricky when we have to set the actual size of the font, bc there are a lot of way to refer to the size the text or objects in CSS. 

Absolute Units:
Let's start with pixels (px), not remmended for responsive websites.

>font-family: The families depend mainly on the browser and OS, there  are font families that are very common in some machines but not in others. So it doesn't mean that your site will crash, but it might not look like you expect.
We canprovide a list of font families as backups, ex: font-family: verdana, fantasy, arial, sans-serif;
You can select a whole font family or just a family font memeber.


