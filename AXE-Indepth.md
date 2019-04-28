AXE was created to solve animaion issues as well as reduce the time of writing animations. It works with simple transitions, simple animations and complex animations. Example Usage of AXE are: Hover Buttons, Modal and Modal Transitions and so on.

AXE has 3 modes: 
### The Core:
It takes an object as argument when you call the function and comiles the elements of this object into completely css form. The keyframes for axe is written somewhat like css keyframes but in an abridged manner so making the time for writing animations lesser. Below is an example of axe core: An hoverable Button.
```
$but_ani = $XE.new({
    t: .2,
    n: "popover",
    pseudo: "after",
    a: "AT0% w:0; AT100% w:100%;",
    m: "forwards"
});
```
### The Controls:
### The Easy-axe:
### The Moments: