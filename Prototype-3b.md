### Make your owns captions
Na de mislukte poging van webVTT, kreeg ik wat advies en hulp van Vasilis. Hij zei: _"Als je erachter komt dat de huidige conventies niet werken, laat deze dan links liggen."_       
Ik moest dus zelf aan de slag in HTML, CSS en JS. Ik kwam er alleen niet zo goed uit hoe ik ervoor kon zorgen dat de goede captions zichtbaar werden op het juiste moment.        
Hij heeft mij toen geholpen met het hoe ik mijn eigen captions zou kunnen maken voor dit prototype. Hij heeft toen een basic functie geschreven waar ik de tijden in kon zetten en zo stuk voor stuk, de goede captions bij het beeld kon laten zien.  De code kan je hieronder zien:

```js

let video = document.querySelector("video");


let ttime = 0;
video.onplay = function () {
    setInterval(function () {
        ttime += 0.1;
        zetClasses();
    }, 100);

function zetClasses() {
    if (ttime > 0.525 && ttime < 2.43) {
        document.body.classList.add('text1');
    }
    if (ttime > 2.43 && ttime < 2.564) {
        document.body.classList.remove('text1')

// ... etc
```

Dit zorgt ervoor dat alle tekst in HTML stond en dus alle CSS properties zouden werken want het zijn div elementen. Hieronder een paar voorbeelden hoe dit dan met CSS werkte:

```CSS
/* Wanneer er in JS een class wordt toegevoegd aan de body, wordt hier elke keer de opacity naar 1 gebracht */
.scratch, .scratch div:nth-of-type(14), .hmm, .hmm div:nth-of-type(15),.squish, .squish div:nth-of-type(16), .clang, .clang div:nth-of-type(17),
.squeak, .squeaking div:nth-of-type(18), .squish2, .squish2 div:nth-of-type(16){
    opacity: 1;
} 
/*Nu kon ik dus animaties toevoegen */
@keyframes stretch {
      0% {
    transform: scale3d(1, 1, 1);
    left: 60%;
    
  }

div:nth-of-type(5){
    /* opacity: 1; */
    left: 65%;
    animation: stretch 2s infinite;
    animation-direction: normal;
    animation-delay: 170ms;
}
```

#### Je kan dit prototype [hier](https://kiara1404.github.io/human-centered-design-2122/index.html) live bekijken. It's an still work in progress, so definitely not finished!

