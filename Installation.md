### Through NPM:
```npm install axe-light```

### Through CND:
Add this between the `<head>` tags
```
<script src="http://code.mjmltd.com.ng/axe/axe-VERSION-NUMBER-/-TYPE-.js"></script>
```
The -TYPE- can be (axe-html, axe-easy or axe).
or
```
<script src="http://code.mjmltd.com.ng/axe/@axe/-TYPE-.js"></script>
```
For latest version

Check if installed, place before `</body>`

```
<div id="axe-test">Testing AXE</div>
<script>
$axe = $XE.$({
    t: 0.5,
    n: "axe-test",
    a: "AT0 o:0; AT0.5 o:1;"
});
$axe.apply("#axe-test");
</script>
```