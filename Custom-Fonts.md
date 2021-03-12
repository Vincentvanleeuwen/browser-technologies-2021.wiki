### Wat zijn Custom Fonts?

Custom fonts zijn lettertypes die je extern in laad op een website. 
Denk hierbij bijvoorbeeld aan Google Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=Open+Sans&display=swap" rel="stylesheet">
```
of aan @font-face 
```css
@font-face {
  font-family: "Open Sans";
  src: url("/fonts/OpenSans-Regular-webfont.woff2") format("woff2"),
       url("/fonts/OpenSans-Regular-webfont.woff") format("woff");
}
```
en andere manieren om lettertypes in te laden.

## Mogelijke problemen bij het uitschakelen van custom fonts

Het zou er voor kunnen zorgen dat het er iets minder gelikt uit zou kunnen zien dan zou horen.
Er zou bijvoorbeeld wat tekst uit een vlak kunnen lopen, of dat er te veel witruimte op een plek ontstaat. 

Iconen worden niet ingeladen, als er dus geen labels bij de iconen staan weet je niet waar deze iconen naartoe leiden of voor staan.

## Voorbeelden

In het volgende voorbeeld zie je de snelheid van het laden van de fonts in de website.

![JellyPepper zonder fonts](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/fontsjellypepper.png?raw=true)

Het komt in totaal uit op 45ms voor het laden van alle fonts. 

![JellyPepper Met fonts](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/fontsjellypepper2.png?raw=true)

Het scheelt dus circa 45ms.

![Diviners met fonts](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/diviners.png?raw=true)

Alhoewel deze website minder fonts gebruikt, zie je toch dat er ook verschil zit in lettertypes. Met maar drie lettertypes om te laden zit de laad tijd al op 156ms.

![Haslam met fonts](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/haslam.png?raw=true)

Haslam maakt gebruik van een iconfont. Je ziet ook gelijk dat het erg verandert qua laad tijd. Voor een iconfont wordt er bij Haslam 943ms gewacht!
Dit totaal maakt het wachten 1351ms. Dit kan er dus snel voor zorgen dat de website slomer gaat laden.

In de meeste gevallen valt het dus mee hoeveel verschil in laad tijd er is.
Zodra er gebruik wordt gemaakt van een iconfont zal dit wel invloed hebben op hoe snel de website laad.

## Hoe schakel je fonts uit?

Er zijn een aantal manieren. Het makkelijkste is om gebruik te maken van de extension uBlock origin.

![uBlock Origin Interface](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/ublock.png?raw=true)

Je kunt de extension openen via het icoon vlak naast het menu rechtsboven.
Vervolgens kun je op het icoon met de letters klikken om remote fonts uit te schakelen.

Om te checken hoeveel tijdsverschil er in zit kun je gebruik maken van de console. Open de network tab en ga naar de tab 'fonts'
Je ziet hier nu alle fonts die worden ingeladen door de website.
Door rechtermuisknop op een font te klikken en op block url te klikken zorg je ervoor dat het font geblokkeerd wordt.

Als je alleen local fonts (@font-face) wilt uitschakelen kun je ook gebruik maken van de console.
Open je console, in de console open het menu met de drie puntjes, vervolgens open je more tools en klik je op renderer.
Hier kun je aangeven geen local fonts te willen zien.


## Bronnen 
[Disable web fonts in google chrome](https://msfn.org/board/topic/176837-disable-web-fonts-in-google-chromemozilla-firefox/)

[How to turn off local fonts to test google fonts](https://stackoverflow.com/questions/33205574/how-to-turn-off-local-fonts-to-test-google-fonts)