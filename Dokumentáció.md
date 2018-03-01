# Feladat specifikálása
A feladat egy olyan mobilalkalmazás megvalósítása, amely nyomon követi a felhasználó futását és valós időben kiértékeli.
A futás megkezdése után nyomon követhető az eddig megtett útvonal térképen, a futás időtartama, a megtett távolsága és az aktuális sebessége. Lassulás esetén a telefon figyelmeztet. A sétával, az átlagos futótempóval, illetve a gyors futással megtett távokat eltérő színnel jeleníti meg a térképen. A hosszabb pihenők helyeit is feltünteti. Mikor a felhasználó befejezte a futását, az aktuális futásának statisztikái automatikusan elmentésre kerülnek. A korábbi futásainak eredményét egy másik menüpont alatt tekinthető meg. A már szükségtelen futások adatai törölhetők. A futásra rákattintva a részletes leírása jelenik meg. Ekkor látható a futás útvonala, átlagsebessége, időtartama, útvonal hossza és a megtett szintkülönbség.

# Tervezés
## Felhasználói eset diagram
A felhasználói eset diagram [itt](https://github.com/kanyokristof95/Running-Tracker/tree/master/Dokumentacio/Use_case) érhető el.
## Drótvázterv
TODO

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


# Továbbfejlesztési lehetőségek
## Facebook integráció
Az alkalmazásból be lehet jelentkezni a Facebook közösségi oldalra, ekkor névre szólóan köszönt, illetve a futás eredményeit meg is lehet osztani ismerőseinkkel.
## Kalória számolása
Újabb menüpontban meg lehet adni a felhasználó pontos adatait (testsúly, magasság, nem), melyek segítségével a futás részletes adataiból megbecsli az elégetett kalóriát.
## Futási figyelmeztetések személyre szabásai
A felhasználó megadhatja milyen értékek esetén figyelmeztessen (megtett távolság, futás időtartama, adott sebességkorlát alatt).  
 
           
