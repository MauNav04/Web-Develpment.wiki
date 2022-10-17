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
