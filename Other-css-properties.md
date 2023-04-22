## Opacity and Alpha channel

This is related to transparency.
Uses the syntax rgba (red,green,blue,transparency).
Applies to one element at a time.
* This can be also applied with hex syntax. Just add two extra digits.


Opacity works in a different way, it will be applied to an entire element and its content.
opacity(val) -- val goes form 0 to 1.

## Position

Sets how an element is position in a document... 
Afectos other four porperties (top,right, bottom and left)
* Important possble values:
1. Static: Elements are set as static by default. These are not affected by top, bottom ...

2. Relative: We can add an offset relative to itself (relative to what its normal position would be) using top, right ...

3. Absolute: This takes an element off the normal flow of a document. But it positions the element relatively to its closest positioned parent element.

4. Fixed: Similar to absolute, but it doesn't consider any parent elements. Its always positioned relatively to the Initial containing block. A fixed element will always remain visible in screen. Is not affected by scorlling.

## Transitions
This will give the sense of animation objects or attributes.
You can select an entre object and all its properties will take a certian amount of time to change.
You can also select an specific property and specify a time for its transition.
It is also possible to set a time before the transition begins. (A delay)

There also timing functions that will give different behaviors through time to the properties transitions.


