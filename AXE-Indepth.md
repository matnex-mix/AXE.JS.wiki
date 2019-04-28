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
$but_cont = $but_ani.apply("#but");
```
### The Controls:
The Developers of axe made sure they provided adequate and favourable controls for axe to perform magnificently. With axe you can PAUSE, PLAY, RESUME, RESTART, END animations even not created with axe. Examples below:
```
$but_cont.start();
$but_cont.end();
```
### The Easy-axe:
### The Moments: