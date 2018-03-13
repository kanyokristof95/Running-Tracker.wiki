### Fejlesztőkörnyezet:
* Visual Studio 2017 15.5.7

### Szükséges workload-ok:
* .Net desktop development
* Mobile development with .NET:
  * Xamarin Workbooks
  * Xamarin profiler
  * Xamarin Remoted Simulator
  * Xamarin SDK Manager
  * Android NDK (R138)
  * Android SDK setuo (API level 25)
  * Java SE Development Kit (8.0.1120.15)
  * Google Android Emulator (API level 25)
  * Intel Hardware Accelerated Execution Manager (HAXM) (global installer)

### Egyéb szükséges programok:
* **UML diagramokhoz:** Enterprise Architect 12.0.1215 Corporate Edition
* **Drótváztervhez:** Balsamiq Mockups 3

### Új projekt:
* File -> New -> Project -> Android -> Blank App

### Alkalmazás Android-on való futtatása:
* **Telefonon:** Beállítások -> A telefonról -> Build-szám (7-szer kell rákattintani)
* **Telefonon:** Beállítások -> Fejlesztői lehetőségek -> "USB hibakeresés" és a "Fejlesztői lehetőségek" bekapcsolása
* A telefon összekötéssel a számítógéppel USB kábel segítségével
* Az adatokhoz való hozzáférés engedélyezése
* A Visual Studio-ban a megfelelő eszköz kiválasztása
* **Megjegyzés**:
  * Néha letiltja az "USB hibakeresés"-t, ilyenkor újra engedélyezni kell
  * A projekt futtatását érdemes telefonon keresztül futtatni (USB-n keresztül), de ha ez nem lehetséges, akkor Android Emulator-ral érdemes
  * Amennyiben ennek ellenére sem működik megfelelően, akkor részletes leírás [itt](https://developer.xamarin.com/guides/android/getting_started/installation/set_up_device_for_development/) található

### APK kiexportálása
* < ProjectName >->Properties->Android options->"Use Shared Runtime" kikapcsolása
* < ProjectName >->Archive->Distribute (miután befejeződött a feldolgozás)->Ad Hoc->Signing Identify->Save As
* A telefonra felmásolni az archivált APK állományt, és feltelepíteni
* Miután elvégeztük a kiexportálást, vissza kell állítani a "Use Shared Runtime"-ot, különben a deploy folyamatnál hibát fog jelezni (amennyiben Android emulator-ral akarjuk fordítani)

### Térkép integrálás:
* Részletes leírás [itt](https://github.com/kanyokristof95/Running-Tracker/issues/5) olvasható

### Felhasznált tartalmak
A programban szereplő ikonok a [https://material.io/icons/](https://material.io/icons/) oldalról származnak.