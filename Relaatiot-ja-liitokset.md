# Relaatiot
Termillä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relaatiotermiä kuitenkin käytetään
silloin, kun puhutaan, miten kaksi taulua kytketään toisiinsa perus-viite-avainparin avulla. Pyrkimyksenä on estää
virheellisen tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla vopidaan myös rajoittaa tietojen pävittämistä
ja poistamista tietokannasta. 


Taulujen välistä relaatioita on esim. seuraavat:

* Yksi-yhteen -> turha, taulut voidaan yhdistää yhdeksi tauluksi
* Yksi-moneen -> tavoite
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi

https://i.imgur.com/4sSQD50.png

Ylläolevassa kuvassa on yksi-moneen-relaatio `Töntekijä` -taulun ja `Liittymä` -taulun välillä. Pallo tarkoittaa nollaa, pystyviiva yhtä ja haarukka montaa. Relaation tyyppi luetaan "yhdellä työntekijälle nolla, yksi tai monta liittymää". Kuvassa on standardoitu esitystapa. Useimmat tietokannan hallintajärjestelmät esittävät tämän eri tavalla, esim. SQL Server näyttää relaation muodossa:

https://i.imgur.com/hcOIvsu.png

Avain kuvaa yhtä ja äärettömän 