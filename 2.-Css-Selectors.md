Selectors are a way to style the elements of the page depending on certain parameters.

## Universal selector 
\* {
  backgorund-color
}

## element selector: 
This would be just reffering to an specific element such as a button, and it will style all the buttons in the page as required

## Multiple elements: 
You can style various elements with the same attributes, just use a comma to separate them
h1,h2 {
  color
}

## The ID Selector: 
We can specify an ID to an specific HTML element, so we can use that ID reference in CSS to style that specific element. The syntax for the ID selector is using a # before the ID name.

#signup {
   color: asda;
}

There can only be one ID for an specific element, an ID cannot be used twice.
There are other approaches, to give specificity, the idea is not to have ID all over the page

## The class Selctor: 
We will follow a similar idea as an ID # we can have groups of elements and style them similarly. A class selector can be used for multiple and different elements all accross the page. Is like a **Sticker** that we put into the elements that we want to return to and have them with specific characteritics. The sintax is .class name {attributes}

## Descendant selector
This one will help us with elemets nested in other element, similar to parent child concept or inheritance.
syntax is  element1+space+element2 {attributes}
ex: select all the <a>s nested inside an <li>
li a {attributes}

This can also be mixed with classes. If we have a parent element and we callout any element that is its children somewhere, it doesn't matter how many levels below the children element is, it will be considered.

## Adjacent Selector
This one selects an element immediately preceeded by another element. The elements are in the same level, there is no parent-child relation.
syntax: element 1 + element2 {}

## Direct descendant/child
Simial to the descendant selector, but at the name explains this time the relation has to be direct.
Syntax element1 > directchild {}

## Attribute selector
Selects an element based on a particular attribute
input[type="text"]{}

There are different examples for this attribute selector, there are ways to make it able to select a wider range of options changing the synyax.

*** _IF we have a class_ or an attirbuta that is the same across different elements we can do element.attribute  in order to access to the attribute of that specific element only

## Pseudo classes
These are keywords added to a selector that specifies a special state of the selected element
:hover 
:active
:checked
:nth-of-type()
Are some examples, here you can use the pseudo classes to add fuctionality to an element.
All of then use a colon(:) at the beginning

## Pseudo elements
We should use (::) to select them ...
::after - When you use a class to define an element or section of the page - you can add something that appears or happens after the class is used
::before
::first-line
::first-letter
::selection

Pseudo classes are states - pseudo elements are sections or parts of an element

## The Cascade

The order your styles are declared in and linked to matters!
If an attribute is declared for a certain element, we must keep the logic of what we're doing. CSS takes the last input of an element and that would be the final result. If we want something to be a certain color but X lines latter we change that color, the last input is the one that'll be shown to the user.

## SPECIFICITY
This concept relates to how specific your being when styling an element. 
If you have two elements with the same type of selectors, the one that has the most selectors of its type will win... but there's more.
The selectors have a hierarchy of relevance:
IDs > Class, Attribute, pseudo class selectors > Element and pseudo element selectors

And this hierarchy will be maintained independently of the amount of selectors of a type that we have... 10 element selectors is not equal to a class selector for example.
** It's worh mentioning that if you have two sections conflicting on the style of an element or section those wont be considered, but if there are more non-conlficting styles, those WILL actually be considered.
** If you have an element with a defined class but in css you define a style for those type of elements in general, that element will take that style despite of having an specific class. Once you define a style for that class, then it will overide it.
For example:

`<section class="x"> </seection>`

`section{bg-color="blue";}`

The section with class x will have a bg-color of blue despite of being of the x class.

![msg1811474736-5938](https://user-images.githubusercontent.com/50973343/206954286-13feb633-fe17-4936-8795-bc7ac822c8e2.jpg)

![msg1811474736-5939](https://user-images.githubusercontent.com/50973343/206954294-fca5005d-05d2-4b4a-a8ff-c3f7a016533b.jpg)

## Inline styles
This are more specific than ID's. It's when you style a certain element directly from the html section.
<a style="x">dasda</a> -> It's in the same html line.
**Not good practice

## !Important
This is a rule that will win over any kind of specificity. Just add "!important" at the end of a property.
It's not a very good practice but might be useful.

## CSS Inheritance
Some properties can be inherited through the elements. 
One element will inherit properties from its closest parent.
There are some components that don't follow this behavior, but it can be forced in a certain property through the command "inherit".
Not all properties can be inherited.