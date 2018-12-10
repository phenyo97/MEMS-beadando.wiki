Elsősorban a parancssorunkat frissítenünk kell.

`sudo apt-get update`

`sudo apt-get upgrade`

Ezen sorok után fel kell intallálnunk a tweepy-t, ezt a következő 3 paranccsal tudjuk. 

`sudo apt-get install python-setuptools`

`sudo easy_install pip`

`sudo pip install tweepy`

Ez után a scriptünk futtatásához, ellenörzéséhez adjuk meg a követekező parancsot.

`sudo python twitter.py`

Ha szeretnénk, hogy ez folyamatos legyen, bizonyos időközönként küldje ki twitterre a hömérsékletet a következő parancsokat kell még használnunk.

`sudo crontab -e`

Legörgetünk a alegaljára és beírjuk a következőt.

`*/60 * * * * python /home/pi/twitter.py`

Mentés után ez a parancs fogja kiíratni twitterre óránként a mért hőmérsékletet.

