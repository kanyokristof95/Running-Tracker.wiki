# Feladat specifikálása
A feladat egy olyan mobilalkalmazás megvalósítása, amely nyomon követi a felhasználó futását és valós időben kiértékeli.
A futás megkezdése után nyomon követhető az eddig megtett útvonal térképen, a futás időtartama, a megtett távolsága és az aktuális sebessége. A sétával, az átlagos futótempóval, illetve a gyors futással megtett távokat eltérő színnel jeleníti meg a térképen. A hosszabb pihenők helyeit is feltünteti. Mikor a felhasználó befejezte a futását, az aktuális futásának statisztikái automatikusan elmentésre kerülnek. A korábbi futásainak eredményét egy másik menüpont alatt tekinthető meg. A már szükségtelen futások adatai törölhetők. A futásra rákattintva a részletes leírása jelenik meg. Ekkor látható a futás útvonala, átlagsebessége, időtartama, útvonal hossza, megtett szintkülönbség és az elégetett kalória. A pontos kalóriaszámoláshoz egy külön beállítások menüpontban kell megadni a nemet, magasságot, illetve testsúlyt. Megadható továbbá sebességkorlát ami alatt, illetve távolság és időtartam aminek megtétele után a telefon figyelmeztet. 

# Tervezés
## Felhasználói eset diagram
[![Felhasználói eset diagram](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/UML/Export/UseCase.JPG)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/UML/Export/UseCase.JPG)
## Drótvázterv
### Futás képernyő
[![MainActivity](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Mockup/Export/MainActivity.png)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Mockup/Export/MainActivity.png)

### Előzmények képernyő
[![HistoryActivity](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Mockup/Export/HistoryActivity-1.png)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Mockup/Export/HistoryActivity-1.png)

### Korábbi futás képernyő
[![OlderRunningActivity](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Mockup/Export/OlderRunningActivity.png)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Mockup/Export/OlderRunningActivity.png)

### Beállítások képernyő
[![SettingsActivity](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Mockup/Export/Settings.png)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Mockup/Export/Settings.png)

## Osztály diagram
[![Osztály diagram](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/UML/Export/ClassDiagram2.png)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/UML/Export/ClassDiagram2.png)

# Feladatmegosztás
## Dóri
* Settings ablak megírása (férfi/nő, testsúly, magasság, figyelmeztetési értékek (idő, táv)) bekérése és mentése
* Futás részletes adatait tartalmazó ablak modelljének megírása (futás értékeinek beolvasása és kiértékelése 
	(idő, táv, átlagsebesség, kalória, ...))
## Pisti
* View-k megírása (Main (futó ablak), History, Aktuális futás adatai (rövid klikk), Aktuális futás térképen (hosszú klikk), Settings)
* Futás során a GPS adatokból a térképre rajzolás (lassú, közepes és gyors tempó)

## Kristóf
* Google Maps API integráció
* GPS jelfeldolgozás
* Perzisztencia réteg (Aktuális és eddigi futások)

## Közös
* Feladat specifikálása
* Dokumentáció elkészítése
* UML diagramok elkészítése
* Tesztelés

# Megvalósított változat
## Képernyőképek
### Program ikon
[![HistoryActivity](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/ScreenShots/ProgrammeIcon.png)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/ScreenShots/ProgrammeIcon.png)

### Program kezdőképernyője
[![HistoryActivity](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Screenshots/Home.png)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Screenshots/Home.png)

### Futás közben
[![HistoryActivity](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Screenshots/Duringrunning.png)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Screenshots/Duringrunning.png)

### Korábbi futások
[![HistoryActivity](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Screenshots/History.png)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Screenshots/History.png)

### Korábbi futás megjelenítése
[![HistoryActivity](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Screenshots/OldRunning.png)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Screenshots/OldRunning.png)

### Beállítások
[![HistoryActivity](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Screenshots/Settings.png)](https://raw.githubusercontent.com/kanyokristof95/Running-Tracker/master/Documentation/Screenshots/Settings.png)

# Továbbfejlesztési lehetőségek
## Facebook integráció
Az alkalmazásból be lehet jelentkezni a Facebook közösségi oldalra, ekkor névre szólóan köszönt, illetve a futás eredményeit meg is lehet osztani ismerőseinkkel.

 
           
