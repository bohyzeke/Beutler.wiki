


# Common issues (in no particular order):


- [Java](#Java)
	- [Java Not Recognized](#Java-Not-Recognized)
	- mainly on a freshly flashed device



## Java

### Java Not Recognized
Nie je zadefinovana cesta pre Java.exe
* Klikni pravým tlačidlom na `My Computer`
* Vyber `Properties`
* Vyber `Advanced System Settings`
* Vyber `Advanced` tab
* Vyber `Environment Variables`
* Oznac `Patch` v `System Variables`
* Klikni na tlacidlo `Edit`
* V hodnotach Variable na zaciatok vloz cestu k bin Jave `C:\Program Files\Java\jre1.8.0_191\bin;`
* Klikni na OK a potom este raz OK
* Restartuj CMD aby sa uplatnily zmeny
* Do CMD napis `java -version`

Po tejto uprave by uz vsetko malo ist bez problemov.
