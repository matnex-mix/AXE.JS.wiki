Basically, animations are controlled with javascript but can also be controlled with HTML see here. There are various control types you can specify: start, pause, play, restart, end; each one of these can be used in thesame way:
```
<script>
    anim = $XE.easy("bounce");
    anim_cont = anim.apply("#element");
    anim_cont.start();
    setTimeout(anim_cont.pause, 1000);
    setTimeout(anim_cont.play, 1000);
    setTimeout(anim_cont.restart, 1000);
    setTimeout(anim_cont.end, 1000);
</script>
```