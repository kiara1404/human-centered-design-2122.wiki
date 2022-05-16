### WebvTT Fails!!
Voor mijn derde prototype was het mij eindelijk gelukt om de tijden van de cues zo te krijgen dat de captions synchroon liepen met het beeld.  Dus ik kon eindelijk aan de slag met CSS en de captions of Marie's dreams maken!     
Helaas ging dit niet hoe ik het wilde. Ik had namelijk al twee testen gedaan en wist wat Marie fijn zou vinden. Veel wat ik in mijn plan had om te doen, ging dus echt niet met HTML en CSS.
Ik ben erachter gekomen hoe gelimiteerd het huidige systeem voor captions in HTML en CSS is. Hieronder heb ik kort wat code staan om te laten zien hoe het aanpassen van de captions in zijn werking zou gaan:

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

4
00:00:12.245 --> 00:00:13.245 line:16 position:50% align:middle size:40%
<v ah>Aw, man...</v>
```

Je kan dus binnen je webVTT file tekst verschillende elementen toevoegen: 
* Een Voice Tag --> <v>
* Een Bold Tag --> <b>
* Een Ruby Tag --> <ruby>
* Een Ruby Text Tag --> <rtt>

Ik gebruikte dus de voice tag, want deze kan je stylen met CSS. Echter, kan je vrij weinig stylen. Er zijn maar een paar CSS properties die werken en het is echt een heel gevecht. Ik kon niet eens de standaard background-color styling aanpassen. Alle tekst had standaarde een vrij donkere half transparante achtergrond. 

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

Uiteindelijk heb ik ervoor gekozen om niet met WEBVTT files te werken omdat ik niet de dingen kon doen, die ik wilde doen. Bijvoorbeeld, ik wilde bepaalde tekst animeren, dit ging totaal niet.   
Ik heb dit dus ook niet aan Marie laten zien, want ik wist zeker dat ik dan dezelfde feedback terug zou kregen die ik bij de vorige test kreeg.
Je kan wel dit prototype [hier](https://kiara1404.github.io/human-centered-design-2122/prototype3a.html) bekijken 