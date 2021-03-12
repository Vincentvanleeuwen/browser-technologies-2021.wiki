<!---
Elke student onderzoekt 2 features
Zoek uit welke problemen de features kunnen veroorzaken (verzamel cijfers, meningen, ervaringen)
Zoek uit hoe je dit kunt testen (hoe kun je een feature ‘uitzetten’)
Vind een aantal sites waar dit ook problemen oplevert (uit je directe omgeving)
Beschrijf hoe je dit kan fixen
-->
# Cookies

Cookies zijn kleine bestandjes met tekst die op de computer van de gebruiker worden opgeslagen. Ze kunnen maar maximaal bestaan uit 4kb, dit betekent dat het niet mogelijk is om grote stukken data op te slaan.
Het wordt bijvoorbeeld gebruikt om te onthouden wat er is ingevuld in een formulier dat je nog niet hebt afgerond. Wanneer de gebruiker op een later moment de site weer opent, staan de velden die de gebruiker bij de vorige sessie had ingevuld nog steeds in het formulier.

Er zijn drie type cookies
- Session cookies
  Worden vaak gebruikt door de overheid en banken. De cookies zullen na een bepaalde tijd automatisch verwijderd worden.
- Permanent cookies
  Deze cookies zul je handmatig moeten verwijderen. Ze worden vaak gebruikt om gebruikersdata te onthouden zoals "keep me logged in" en "remember me".
- Third-party cookies
  Dit zijn vooral marketing en advertentie cookies. Vaak zitten deze cookies in sites in de vorm van banners.

Op vrijwel alle sites tegenwoordig krijg je een cookie melding, iedereen klikt blindeloos op het accepteren van de cookies, maar wat voor het effect het daadwerkelijk heeft weten we niet. Vandaar dat ik dit ga onderzoeken door naar verschillende sites te kijken en wat het effect van cookies en geen cookies heeft op de site.


## Mogelijke problemen

Door gebruik te maken van cookies maak je jezelf een makkelijker doelwit voor hackers. De cookies onthouden jouw wachtwoord in een bestand op jouw computer. Dit betekend dat hackers gemakkelijk al deze bestanden kunnen uitlezen om zo je gevoelige data te stelen.

Hiernaast bestaan er ook zogenaamde malicious cookies. Deze cookies zijn bestemd als spyware en verkopen jouw cookies door aan mensen die vervolgens spam mails sturen.

Ook kunnen cookies ervoor zorgen dat je internet slomer wordt als je teveel cookies hebt opgeslagen. Als de cookies verwijderd worden zorgt dit er weer voor dat de websites waar jij vaak naar toe gaat minder snel laden. Dit komt omdat zonder cookies moet de site alle content opnieuw laden, dit zorgt voor de lange laad tijd.

Als je erg op je privacy bent is het niet verstandig om cookies te gebruiken. De cookies kunnen zo al je stappen volgen. Misschien is het in dat geval beter dat je in incognito modus gaat browsen, incognito modus gebruikt namelijk geen cookies.

## Voorbeelden

### Amazon
Laten we beginnen met een bekende, amazon.nl.
![Amazon zonder cookies](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/amazon1.jpg?raw=true)
Op het eerste gezicht lijkt er niet zo veel aan de hand, tot dat je probeert om de cookie melding uit te schakelen- dat kan niet.
Wanneer je vervolgens verder kijkt en een mooi product hebt gevonden om te kopen klik je op bestellen en krijg je dit scherm te zien:
 
![Amazon inloggen zonder cookies](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/amazon2.png?raw=true)
Je kunt dus letterlijk geen producten bestellen als je cookies blokkeert op je browser.

### Reddit
Reddit is een forum met veel verschillende onderwerpen. De site zonder cookies ziet er dus heel anders uit dan de site met cookies.
![Reddit zonder cookies](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/reddit.png?raw=true)

Als je reddit opent zonder cookies zie je dus een aantal grijze vlakken waar helemaal niks in staat. Alleen de non-gepersonaliseerde elementen staan op de pagina.
Even ter referentie, de website wanneer cookies aanstaan:
![Reddit met cookies](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/reddit2.png?raw=true)
Je ziet hier dat de grijze vlakken nu ingevuld zijn, en er een hele andere layout is toegepast.

### Gyazo
Tijdens het maken van screenshots terwijl ik mijn cookies uit had staan kwam ik erachter dat ik de screenshots die ik heb genomen helemaal niet meer kan bekijken zonder cookies. De normale website van [gyazo](https://gyazo.com) is echter wel volledig functioneel, maar dat is dan ook een statische website.
![Gyazo Screenshot page](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/gyazo1.png?raw=true)
![Gyazo homepagina zonder cookies](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/gyazo2.png?raw=true)

### TinyPNG
TinyPNG past ook zijn content aan wanneer cookies geblokkeerd worden.
![TinyPNG zonder cookies](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/tinypng.png?raw=true)
De site denkt dat we een oude browser gebruiken omdat we cookies blokkeren, daarom staat overal op de pagina "try a new browser!".
Ter referentie:
![TinyPNG met cookies](https://github.com/Vincentvanleeuwen/browser-technologies-2021/blob/master/img/tinypng2.png?raw=true)

## Uitzetten van cookies

Het uitzetten van cookies is zeer gemakkelijk. 

In Chrome, open simpelweg je instellingen via het menu rechts boven.

Onder het Privacy kopje staat "cookies en andere site data" klik hierop.

Hier kun je aangeven welke cookies je toestaat of niet. (dit verwijderd je cookies niet)

## Bronnen
[What Are Cookies & Why Are They Important](https://www.websitepolicies.com/blog/cookies#:~:text=The%20stolen%20cookies%20allow%20the,personal%20information%20to%20malicious%20users.)

[What Happens When You Delete Cookies?](https://smallbusiness.chron.com/happens-delete-cookies-52972.html)

[What the Hell Are Cookies, and Why Should You Delete Them?](https://www.thrillist.com/tech/nation/how-to-clear-delete-cookies)
