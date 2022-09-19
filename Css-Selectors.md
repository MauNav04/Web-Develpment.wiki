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