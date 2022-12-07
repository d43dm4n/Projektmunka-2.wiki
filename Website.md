# A weboldal
Készítette: Pintér Szilveszter

## Felépítés
A Weboldal alapvetően 3 Fő oldalból áll: 
### Index
- Itt vannak a vizualizációhoz felhasznált grafikonok
 Itt láthatunk 1 piros keretes állapot üzenetet, illetve 4 grafikont
1. Hőmérséklet
2. Páratartalom
3. Fény
4. Nedvességszint
### Rólunk
- Egy rövid leírás arról, hogy a projekt voltaképpen miből is áll.
### Elérhetőségek
- Az e-mail cím, ahol a csapat tagjait el lehet érni.
## Technikai háttér
- A weboldal szöveges formázásához html-t használtam. 


     HTML5-ös szabványt alkalmazva.

- A html alapot egy css file-al formáztam. Minden részéhez ugyanazt a css filet használtam az egységes design kialakítása érdekében. Elérési útvonal: Website/

- A weboldalt a www.000webhost.com -on hostoltam, mert itt a mögöttes SQL adatbázist is fel lehetett építeni ingyen. Itt a weboldal http és https alapon is elérhető, de célszerű a https-t választani a javascript diagramok megfelelő megjelenése érdekében.

- Az ardunio-tól származó adatokat egy php script küldi tovább a mysql adatbázisnak. Http Post request segítségével, Az eszköz authentikációját pedig egy php-arduino oldalon is egyező api key ami biztosítja. Elérési útvonal: Website/php/

- Az adatbázisból a lekérdezést ugyanígy php scriptek hajtják végre. Ezek a scriptek a Website/php/data mappában találhatóak.

- A lekérdezett adatokat Chart.js javascript extension segítségével diagramokká alakítjuk. Ezeket a scripteket a html file meghívja, így a Weboldalon is megjelenik. A megfelelő tagek segítségével pedig esztétikusan tagoltá válik. A javascript file-ok a Website/js mappában vannak. 

- A Weboldal alján linkeltem a github oldalt a könnyű elérés érdekében.
 
- A design reaktív, így a legtöbb nagy felbontású okostelefon képernyőjén gond nélkül megtekinthető, és használható, valamint a különböző ablakméretekhez is alkalmazkodik Minimális ablak szélesség : 300 pixel.

- A jól olvasható, és felhasználóbarát szövegek érdekében sans sherif fontot használtam.

### Felhasznált színek
- snow
- lightcyan
- lavander
- whitesmoke
- dodgerblue
- azure
- lightblue
- red
- paleturquoise
- lightskyblue
- steelblue
- blueviolet
- aquamarine
- aliceblue
