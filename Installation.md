This installation can't work yet we have no release of AXE.JS
### Through NPM:
```npm install axe.js@-VERSION-NUMBER-```

### Through CND:
Add this between the `<head>` tags
```
<script src="http://code.mjmltd.com.ng/axe/axe-VERSION-NUMBER-/-TYPE-.js"></script>
```
The -TYPE- can be (axe-html, axe-easy or axe).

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