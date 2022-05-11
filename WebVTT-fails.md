```
WEBVTT

1
00:00:00.525 --> 00:00:02.243 line:16 position:50% align:middle size:30%
Hey, twig!

2
00:00:02.565 --> 00:00:03.964 line:16 position:50% align:middle size:30%
Come here.

3
00:00:04.445 --> 00:00:05.673 line:16 position:50% align:middle size:30%
Come on.

00:00:05.445 --> 00:00:06.500 line:10 position:25% align:middle size:10%
<v click>*click click*</v>

00:00:07.445 --> 00:00:08.500 line:10 position:30% align:middle size:10%
<v click>*click click*</v>

00:00:09.445 --> 00:00:10.500 line:9 position:35% align:middle size:10%
<v click>*click click*</v>

00:00:11.445 --> 00:00:12.000 line:9 position:40% align:middle size:10%
<v click>*click click*</v>

4
00:00:12.245 --> 00:00:13.245 line:16 position:50% align:middle size:40%
<v ah>Aw, man...</v>
```

```css
video::cue(v[voice="ah"]) {
    letter-spacing: 20px;
    padding: 1em;
  background-color: teal;

    }

::cue(v[voice="click"]){
      background-image: none;
      font-size: 14px;
      font-style: italic;
}

::cue(v[voice='Test']) {
   color:#fff;
   background:#00dd63;
   background-size: 30px;
   /* font-weight: 800;
   font-size: 3em; */
   font-stretch: extra-expanded;

   
}
```