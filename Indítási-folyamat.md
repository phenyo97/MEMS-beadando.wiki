Parancssorban megnyitjuk a _config.txt_ fájlt 

`sudo nano /boot/config.txt` 

paranccsal és egy plusz sorral bővítjük, **dtoverlay=w1-gpio**, a legalján. Ez arra szolgál, hogy a hőmérő szenzorunkat 1 wire-ként kezelje és működtesse.
Ezután szükségünk lesz egy reboot-ra, hogy a parancsunk működjön.

`sudo reboot`

Miután ójraindult még szükségünk van pár commandra ami elengedhetetlen a hőmérő futtatáshoz.

`sudo modprobe w1-gpio`

`sudo modprobe w1-therm`

Ezután megnyitjuk a wire 1 könyvtárunkat ahol elérjük a hőmérőnk egyedi azonosító kódjával ellátott mappánkat, amivel majd a későbbiekben a kódunkban tudunk hivatkozni.

`cd /sys/bus/w1/devices`

Miután elértünk ebbe a lönyvtárba egy `ls` paranccsal kiíratjuk a mappa nevét, itt kijelzi a számunkra az egyedi azonosítót, erreazért van szükség mivel egyszerre több hőmérő szenzort is tudnánk csatlakoztatni.
Ezután belépünk ebbe a könyvtárba

`cd ___` a "___" helyére helyettesíthetjük be az azonosítónkat.

`cat w1_slave`

Ez a parancsunk arra szolgál, hogy a megadott hőmérőnkön mért hőmérsékletet kiírja ezzel is ellenőrizve, hogy működik-e a szenzor. Itt egy 10000-es nagyságú számot látunk a kiírt adatok végén melyben az első két szám az egész majd a másik hátom a tizedet jelöli ami a pillanatnyi mért hőmérséklet.
Ezután kilépünk teljesen a mappákból a `cd..` parancsal.

Visszalépünk az alapunka a `cd home` parancsal, itt ismét egy `ls`segítségével lekérjük az itt található fájlokat.
 
Visszalépünk a pi-ba a `cd pi` -al. 

Itt a scripteket megynitjuk `cd scripts/`és innen hivatkozunk az előre megírt kódunkra `v1 valami.py`. 

Megjelenik a kódunk, ahol mi importáltuk az **os**-t illetve a **time-ot**, engedélyezzük a szenzort, hivatkozunk a könyvtárra ahol a w1 fájljai vannak, beolvassuk a fájl sorait majd kiíratjuka  képernyőre a hőmérsékletet.

Kilépünk ebből a kódból és csak szimplán futtatjuk a következő kommandunkat:

`python valami.py`

folyamatosan meg fog jelenni az éppen mért hőmérséklet a konzolban.



