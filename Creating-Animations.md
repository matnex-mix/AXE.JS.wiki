Let us now explain in detail how to create animations.
## For JAVASCRIPT lovers:

```
<div id="axe-test">Testing AXE</div>
```
Creates an Element That will host the animation
```
<script>
    anim = $XE.$({
        t: 0.5,
        n: "axe-test",
        a: "AT0 o:0; AT0.5 o:1;"
    });
```
`$XE.$()` creates an animation with the specified argumants like JQUERY
```
{
    t: "0.5",
    n: "axe-test", 
    a: "AT0 o:0; AT0.5 o:1;"
}
```
A javascript Object, the heart of the animation. It Requires 3 compulsory properties:
- t - animation-duration, 
- n - animation-name, 
- a - animation-keyframes-sequence

5 optional properties:
- d - animation-delay, 
- m - animation-fillmode, 
- f - animation-timing-function, 
- z - animation-direction, 
- i - animation-iteration-count;
```
    //Apply the animation to any html element
    anim.apply("#axe-test");
</script>
```
## For HTML lovers:
```
<div id="axe-test"
    axe-t="0.5"
    axe-n="axe-test"
    axe-a="AT0 `o:0 AT0.5 `o:1 " axe-start>
    Testing AXE
</div>
```
Create an host element and bind it with its animation. This Mode Requires 3 compulsory element attributes:
- axe-t - animation-duration, 
- axe-n - animation-name, 
- axe-a - animation-keyframes-sequence

5 optional properties:
- axe-d - animation-delay, 
- axe-m - animation-fillmode, 
- axe-f - animation-timing-function, 
- axe-z - animation-direction, 
- axe-i - animation-iteration-count;

`axe-start` an html attribute saying whether to automatically start the animation or wait for a command.

### animation-keyframes-sequence
This is more like a css keyframe code but in a minified way.

##### In CSS: for blinking text
```
@keyframes text-blinking {
    from {
        opacity: 0;
    }
    to {
        opacity: 1;
    }
}
```
##### In AXE: 

```
AT0 o: 0; AT100% o:1;
```

### Creating An Animation (Part 2)
#### Explaining (animation-keyframes-sequence)
AXE was built to also reduce the pain of writing animations keyframes, in other words, all AXE keyframes are compiled into the original CSS keyframes.

It starts by defining the timings or percentages (with %): `(AT0) o: 0; (AT1%) o:1;`

The words surrounded by brackets are the timings or percentages. A timing is created by appending the time or percentage the CSS should happen after the capital 'AT' but in the case of percentages the '%' is added thus, valid timings are illustrated below:
```
AT0: (start the CSS at 0s)
AT1.56 (start the CSS at 1.56s)
AT2.05% (start the CSS at 2.05% of the animation duration)
```
After the animation timings comes the CSS styles to add for that timing: `AT0 (o: 0;) AT1% (o:1;)`
The bracketed words are the CSS styles to apply at the corresponding timing thus, `AT0 o: 0;` compiles to `0% { opacity: 0; }` in the real CSS Keyframes.
The CSS property can be formed like:
```
property-shortcode: property-value;
```
or if its a transform-property
```
t: transform-shorthand-transform-value transform-shorthand-transform-value
```
For example to style the margin and scale at 2s would be:
```
AT2.0 m: 5; t: s-1.5;
```
or
```
AT2 m: 5px; t: s-1.5;
```
Both would yield same result.


***The list of accepted property shortcodes can be viewed in the references***