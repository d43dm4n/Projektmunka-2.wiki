## Arduino Kód Wiki
- Először hozzá kell adnunk a használt könyvtárakat valamint deklarálni a változkat amiket majd használni fogunk a késöbbi kódban!
- Középen felveszünk egy dht típusu változót dht névre ami a 2-es pinen fogja a dht11-es páratartalom és hőmérséklet mérőnk adatait kezelni.

![image](https://user-images.githubusercontent.com/112974335/206185949-4f7979bb-29a4-4abd-98c6-085675ac3d8b.png)

- Itt adtunk párnak alap inicializálási értéket, a minvíz az változik attol függően menyi érték alatt már nem tud öntözni a rendszer.

- Következőnek konstans értékeket veszünk fel amik a minimum és a maximum mért értékek az analóg érzékelőkkel így az adatok amiket visszakapunk belőlük százalékban lesznek tárolhatók, valamint beállitjuk az A5-ös pint a relé-pinjének.
![image](https://user-images.githubusercontent.com/112974335/206187118-4c3e6cf9-377f-4706-8607-f759b8454b4c.png)

- Ezek után jön a ESP8266 NodeMCU modul inicializálása valamint egy SerialComs típusu változó inicializálása.
SoftwareSerial-nak meg kell adnunk először melyik pint szeretnénk RX és TX pinnek használni.
SerialComs pedig max küldött és fogadott adatot kéri tőlünk. Itt a default 60 helyett mi 100 - 100 ra állítottuk.
![image](https://user-images.githubusercontent.com/112974335/206187985-f0a83c7a-25e1-4c54-bc51-8b743d4d5cc9.png)

- Következik a void setup() függvény ami lefut programunk elején egyszer.
BandWidth-et 115200 Hz-re, SafeString outputját Serial portra állítjuk, ez hibaüzeneteket is bekapcsolja.
Teszteljük hogy tudunk-e Serial-ra csatlakozni.
![image](https://user-images.githubusercontent.com/112974335/206189469-3441270d-2d50-457f-887f-7df884c1c568.png)

- Pinek Output/input beállítása és alapállapotának felvétele következik! LOW = 0V, HIGH = 5V , gyakorlatilag Ki vagy Be kapcsolt állapot.
Ezek után még mérünk egy Control mintát amihez majd késöbb mért sziíneket tudjuk hasonlíttani.
Elinditjuk a dht változót is.
- Ezzel befelyeztük a Setup() függvényt.

![image](https://user-images.githubusercontent.com/112974335/206191379-7a05d482-4d87-4993-8a00-a397a1c2f40d.png)

- void loop() függvényünk következik ami setuptol különbözően mostantol folyamatosan futni fog ameddig le nem állítjuk.
Coms-t beállítjuk adás és vételre!
Felvesszük az alap változóinkat amiket még nem deklaráltunk majd mindnek értéket adunk.
Analóg típusu érzékelőink nem könnyen felfogható adatot adnak ugyhogy korábban felvett konstans értékek alapján százalékokká alakítjuk ezeket és azt tároljuk.
![image](https://user-images.githubusercontent.com/112974335/206194022-789f21dc-ae90-4bd9-b365-3d85b109ce8a.png)

- Az öntözés kódja következik! Itt egy elméletben Androidrol kapott integer változó alapján switch-case kiválaszt egy öntöző funkciót az előre megadottak közül, az android - arduino kommunikáció hoányában az alapértelmezett 1-es case fut le.
![image](https://user-images.githubusercontent.com/112974335/206194621-01c6d2fe-31ed-44e8-a049-1c434fbcaab0.png)

- Következik az eddig gyüjtött adataink összegyüjtése egy SafeString-be és ennek átküldése Serial-porton NodeMCU-nak.
Itt már a küldött stringet olyan formátumban építjük fel amit majd a weboldal várni fog tőlünk:
Pl.: "&h=10&t=10&m=10&l=10&c=10&n=HUM++"
Notificationt alap Ifekkel építjük fel.
Majd a az üzenetet bezárjuk egy üres String-el.

![image](https://user-images.githubusercontent.com/112974335/206196645-4f1e69b8-d7db-4eb1-ba0f-5fc2fdabe29a.png)

-  2secenként ismétlődik ez az egész ciklus, mivel a dht érzékelő másik típusu ciklusban értelmetlen adatokat mér. 
- Az Arduinora feltöltött Program a GetColors() függvénnyel fejeződik be!
Ebben a függvényben a Színérzékelőnkkel RGB értékeket mérjük és beletöltjük a fentebb deklarált Red, Green és Blue válozókba.

![image](https://user-images.githubusercontent.com/112974335/206197710-e4a6cad5-9812-4c12-abdb-90d2cb83d2fc.png)

