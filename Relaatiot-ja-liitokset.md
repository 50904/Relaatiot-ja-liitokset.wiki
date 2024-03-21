# Relaatiot
Termillä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relaatiotermiä kuitenkin käytetään
silloin, kun puhutaan, miten kaksi taulua kytketään toisiinsa perus-viite-avainparin avulla. Pyrkimyksenä on estää
virheellisen tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla vopidaan myös rajoittaa tietojen pävittämistä
ja poistamista tietokannasta. 


Taulujen välistä relaatioita on esim. seuraavat:

* Yksi-yhteen -> turha, taulut voidaan yhdistää yhdeksi tauluksi
* Yksi-moneen -> tavoite
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi

![javaw_kiNX7K08ml](https://github.com/50904/Relaatiot-ja-liitokset/assets/156064167/e6fbba7e-883a-4a77-b2d7-c886dd7f7f4d)


Ylläolevassa kuvassa on yksi-moneen-relaatio `Töntekijä` -taulun ja `Liittymä` -taulun välillä. Pallo tarkoittaa nollaa, pystyviiva yhtä ja haarukka montaa. Relaation tyyppi luetaan "yhdellä työntekijälle nolla, yksi tai monta liittymää". Kuvassa on standardoitu esitystapa. Useimmat tietokannan hallintajärjestelmät esittävät tämän eri tavalla, esim. SQL Server näyttää relaation muodossa:

![vmware_koFjU9bp8t](https://github.com/50904/Relaatiot-ja-liitokset/assets/156064167/0f697c88-df75-4091-8c9d-c49e5f41fc80)


Avain kuvaa yhtä ja äärettömän merkillä monta.

## Yksi-yhteen relaatio
Seuraavassa esmerkissä yhdellä työntekijälle on yksi työnimike. Relaatio on sallittu, mutta turha, sillä taulut voidaan yhdistää.

![javaw_Pc8AiIkXhl](https://github.com/50904/Relaatiot-ja-liitokset/assets/156064167/cb62c47e-84b1-44d1-a5d0-84092dadaa51)
