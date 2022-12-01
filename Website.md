# A weboldal
Készítette: Pintér Szilveszter

## Felépítés
A Weboldal alapvetően 3 Fő oldalból áll: 
### Index
- Itt vannak a vizualizációhoz felhasznált grafikonok
### Rólunk
- Egy rövid leírás arról, hogy a projekt voltaképpen miből is áll.
### Elérhetőségek
- Az e-mail cím, ahol a csapat tagjait el lehet érni.
## Technikai háttér
- A weboldal szöveges formázásához html-t használtam
- A html alapot egy css file-al formáztam. Minden részéhez ugyanazt a css filet használtam az egységes design kialakítása érdekében.
- A weboldalt a www.000webhost.com -on hostoltam, mert itt a mögöttes SQL adatbázist is fel lehetett építeni ingyen.
- Az ardunio-tól származó adatokat egy php script küldi tovább a mysql adatbázisnak.
- Az adatbázisból a lekérdezést ugyanígy php scriptek hajtják végre.
- A lekérdezett adatokat Chart.js javascript extension segítségével diagramokká alakítjuk. Ezeket a scripteket a html file meghívja, így a Weboldalon is megjelenik. A megfelelő tagek segítségével pedig esztétikusan tagoltá válik.
- A Weboldal alján linkeltem a github oldalt a könnyű elérés érdekében.
- A design reaktív, így a legtöbb nagy felbontású okostelefon képernyőjén is gond nélkül megtekinthető, és használható, valamint a különböző ablakméretekhez is alkalmazkodik
- A jól olvasható, és felhasználóbarát szövegek érdekében sans sherif fontot használtam.