# Életrevaló! – V2.13

## Telepítés
A csomag index.html fájljával cseréld le a meglévő GitHub Pages repository index.html fájlját. Nem kell új repository, adatbázis vagy telepítés. A korábbi index.html biztonsági másolatát érdemes megtartani; visszaállításhoz töltsd vissza.

## Újdonságok
- Nincs időkorlát és 18 fordulós lezárás. Kézzel bármikor befejezhető, a korábbi egészség- és adóssághatár megmaradt.
- 100 különböző küldetés: 24 tudásfeladat, 59 önálló élethelyzet, 17 feltételes következmény. Egy játékmenetben nincs ismétlődés; a döntések alapján elérhető küldetések száma változik. A rezsi, az utazás és a szerencsekártya külön mechanika.
- 17 döntési kapcsolat; a következmény általában 1–3 forduló múlva válik elérhetővé.
- A korábbi mentésből a játék megpróbálja átvenni a pénzügyi, egészségi és küldetésadatokat. A régi verzió nem rögzítette minden döntés pontos előzményeit, így a korábbi döntésekből utólag nem generál új következményt, és a régi küldetéslista nem rekonstruálható teljesen. Az új verzió külön helyi mentési kulcsot használ; az ismétlésmentes teljes élményhez ajánlott új játékot kezdeni.

## Ellenőrzés
Node.js szintaxisellenőrzés; Chromium/Playwright közvetlen HTML-betöltéssel, helyi tároló tesztmásával: dobás, párbeszédablak, késleltetett esemény, mentés-visszatöltés, pénz, egészség, adósság, 100-as felső korlát, 390 px széles nézet. 200 automatizált logikai próbajátékban nem ismétlődtek a küldetések. A helyi fájl és a nyilvános URL megnyitását a környezet blokkolta, tényleges GitHub Pages és fizikai mobil teszt nem történt. A gazdasági értékek és a következmények fiktív szimulációs adatok.
