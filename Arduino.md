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

## NodeMCU Kód
![image](https://user-images.githubusercontent.com/112974335/206198316-0b3f407d-7389-41ab-8a60-0f877355ce78.png)
- Felvesszük a szükséges könyvtárakat és includeoljuk ak ülön letöltötteket.
- SoftwareSerial RX és DX portjait beállítjuk D5 és D6 portokra.
- SerialComs küldési és fogadási llilitát felálítjuk 100 karakterre az alap 60-ról.

![image](https://user-images.githubusercontent.com/112974335/206198964-fe32fdf7-23f1-42cb-9960-33593c621028.png)

- Felvesszük az adatokat amik kelleni fognak a WiFi kapcsolódáshoz és a HTTP request-hez.

![image](https://user-images.githubusercontent.com/112974335/206199478-6f2d2700-dad2-4ec1-94f3-cdb37924757a.png)

- Felvesszük ugyanazt a BandWidth-et mint Arduinon (115200Hz) vagy a Serial kommunikáció nem fog működni.
- SafeString outputját szintén Serial-nak állítjuk.
- SoftwareSerial-t elinditjuk ugyanazon a BandWidth-en mint minden mást is inditottunk.
- Serial Coms változónkat beállítjuk controllernek, ez alatt azt értjük hogy a kommunikációt Arduino és NodeMCU köz a NodeMCU fogja irányítani.
- Teszteljük csatlakozásunkat a Serial-ra egy IF elágazásban.
- Elkezdjük a WIFI csatlakozást 46. sorban majd várunk a WHILE-al amíg nem csatlakozunk a WIFI-re.
- Ezután már csak pár kiirás történik és vége is a setup() függvényünknek.

![image](https://user-images.githubusercontent.com/112974335/206200923-41d62354-e8f6-4b6d-9788-9281411f0e0f.png)

- Felveszünk egy str-nevű stringet amiben fogjuk fogadni az adatokat Serial-ról.
- Coms változónkat Arduinohoz hasonlóan küldés és fogadás függvényel elindítjuk.
- IF ben ha nem üres az üzenetünk akkor kiírjuk egy konverzió után, majd újra leolvassuk az adatot és beletöltjük a korábban felvett str String-be.
- Összefűzzük az API kulcsunkkal és alldata stringben már a végleges üzenetünk lesz, amit ki is írunk.

![image](https://user-images.githubusercontent.com/112974335/206201909-8fb218c4-a397-42dd-af1c-eab870fe8da6.png)

- Ha WiFi kapcsolatunk még mindig fennáll akkor felvesszük a szükséges változókat a http request küldéséhez.
- Csatlakozunk a megadott Szerverhez a client változóval.
- Specifikációkat kitöltjük a header-ben.
- Áttöltjük a httpRequestData stringbe az üzenetünket és egy utolsó kiirás után POST-oljuk és a Respone kódot felvesszük egy új változóba.
- Ezt a kódot ki is írjuk!
- Felszabadítjuk a felvett dinamikushttp változót.
- A delay-t 30 percre állítjuk, ez másodpercekre osztva osztható 2-vel ami az Arduino beállitott delay-e ugyhogy probléma nem merül fel, főleg hogy a NodeMCU a controller a kommunikációban és nem az Arduino.