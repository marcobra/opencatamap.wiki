**Operazioni preliminari da eseguire in dipendenza del vostro sistema operativo per ottenere l'ambiente corretto all'esecuzione degli scripts python ed a rendere disponibili a python i moduli che sono necessari:**

**---- Linux**

in **ubuntu 20.04** installare da terminale:

    sudo apt-get install python-pyspatialite python3-geojson libsqlite3-mod-spatialite

in **ubuntu 17.04** installare da terminale:

    sudo apt-get install libsqlite3-mod-spatialite python-geojson

in **ubuntu 16.10** installare da terminale:

    sudo apt-get install python-spatialite python-geojson

in **ubuntu 16.04** installare da terminale:

    sudo apt-get install python-pyspatialite python-geojson libsqlite3-mod-spatialite

oppure per versioni precedenti ad esempio Ubuntu 14.04: 

    sudo apt-get install python-spatialite

    sudo pip install geojson

Se c'e' un proxy da attraversare (nel mio caso ho impostato un proxy locale con cntml per attraversare il proxy di rete)

    sudo pip --proxy http://127.0.0.1:3128/ install geojson


**---- In Windows installare**

1) python3 https://www.python.org/ftp/python/3.9.1/python-3.9.1-amd64.exe **durante l'installazione di python scorrere le opzioni: è fondamentale attivare l'opzione per aggiornare il path di sistema.**
alla fine di questa installazione se volete esser certi che la variabile path sia stata aggiornata **riavviate Windows** e controllate sia presente alla fine del path di sistema tramite il comando:

    `````echo %PATH%`````

2) installare il modulo geojson tramite easy_install.exe

    `````c:\Python...\Scripts\easy_install.exe geojson`````

    oppure tramite pip

    `````pip install geojson`````


3) installare 7zip servirà a scompattare la libreria qui al passaggio successivo
http://www.7-zip.org/

4) installare sqlite

    sqlite https://www.sqlite.org/2020/sqlite-tools-win32-x86-3340000.zip

5) scaricare mod_spatialite 

    http://www.gaia-gis.it/gaia-sins/windows-bin-x86/spatialite-loadable-modules-5.0.0-win-x86.7z
    scompattarlo in una cartella ad esempio C:\sqlite3 (ma si puo' usare una cartella a piacere) 
    verranno estratti una serie di file .dll ed un file sqlite3.exe, già da qui possiamo testare se il 
    modulo mod_spatialite viene caricato da sqlite3 digitando:

    `````sqlite3 -cmd "select load_extension('mod_spatialite')"`````

    non si devono vedere messaggi di errore, digitare .exit ed invio per uscire da sqlite3.

    Poi bisogna far in modo che i files dll estratti possano essere caricati dinamicamente dagli script python 
    in particolare ci interessa il file mod_spatialite.dll, adottiamo quindi una soluzione per rendere disponibili 
    i files  .dll che non "sporca" il sistema più di tanto ovvero: 
    copiamo tutti i files .dll presenti in C:\sqlite3 (vedi sopra) nella directory C:\python...\scripts\


**---- Mac**
... serve una persona con mac che possa provare a compilare sul suo pc alcune cose al fine di ottenere dettagliato howto da riportare qui