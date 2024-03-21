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

Yhistämisen jälkeen tilanne on tämä:

![javaw_fRxpXwevcB](https://github.com/50904/Relaatiot-ja-liitokset/assets/156064167/14debb92-66a2-4370-9abd-0740c838108d)

## MONTA-MONEEN-RELAATIO
Monta-moneen relaatio ovat mahdollisia ja jopa sallittuja monissa SQL-toteutuksessa. Hyvä tapa on kuitenkin hankittua niistä eroon purkamalla relaatio kahdeksi yksi-moneen relaatioksi. Esimerkissä tyäntekijällä voi olla monta puhelinta, mutta yhtä puhelinta ei voi käyttää useampi henkilö:

![javaw_uk78E69eVE](https://github.com/50904/Relaatiot-ja-liitokset/assets/156064167/10c87a77-e413-4688-968e-d9c4dc456ec9)

Kuvassa on määritelty monta-moneen liitos. Todellisuudessa samaa puhelinumeroa ei voi kirjoittaa `Liittymä`-tauluun toistamiseen, koska se on oltava taulun perusavaintietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä siten, että perusavain muodostuisi puhelinnumerosta ja työntekijäID:sta. Yleisin ratkaisu on kuitenkin tehdä uusi taulu `Liittymän käyttäjä`, joka käyttää viiteavaimina sekä puhelinnumeroa että `TyöntekijäID`:stä.

![javaw_bqSSpWJyrs](https://github.com/50904/Relaatiot-ja-liitokset/assets/156064167/359c273c-f7d9-4b50-8b69-33ae9545d30d)

Taulussa tiedot ovat viiteavaimina, jolloin alkuperäisten taulujen perusavianrakennetta ei tarvinnut muuttaa. Jos tauluissa on jo syötettyjä tietoja, perusavainmuutoskset eivät yleensä enää onnistu.

## Viite-eheys
Relaatioiden avulla on tarkoitus ylläpitää tietojen oikeellisuutta eli viite-eheyttä (referential integrity) tietokannassa. Perusavain-viiteavain-pari estää sellaisen tiedon käyttämisen viiteavaimena, jota ei löydy perusavaimen taulusta. Tämä on tärkeää tietoja syöttäessä (INSERT). Päivitystä (UPDATE) ja poistoja varten voidaan tehdä lisäasetuksia, joiden avulla perusavaimen muutos tai poisto päivittyy automaattisesti viiteavaimeen.

![javaw_yiSEA8MLRv](https://github.com/50904/Relaatiot-ja-liitokset/assets/156064167/298d0f0f-445e-447a-bd1f-da8d9dacb2ea)

*`CASCADE` (vyörytys): perusavaimen muutokset vaikuttavat viiteavaimeen
*`No Action`: viiteavain jää ennalleen 
*`Restrict`: Jos tietoa on käytetty viiteavaimeen, sitä ei voi muuttaa tai poistaa
*`Set Null`: Poistetaan viiteavaimen arvo asettamalla se tyhjäksi 
*`Set Default`: Asetetaan viiteavaimen arvoksi sille määritelty oletusarvo

Taulun tietojen pakollisuus vaikuttaa olellisesti siihen, mitä vaihtoehtoja voi valita.

# Liitosehdot
Relaatiot vaikuttavat tietojen syöttöön, päivittämiseen ja poistamiseen. Vastaavasti tietojen hakeminen (SELECT) halutaan vaikuttaa määrittelemällä liitosehtoja (JOIN). SQL Server luo liitosehtoja automaattisesti relaatioiden perusteella helpottaen ohjelmoijan työtä. Muissa tietokannan hallintajärjestelmissä näin ei tehdä. vaan ohjelmoija joutuu määrittelemään liitosehdot käsin.

* Sisäliitos (INNER JOIN) -> tulee oletuksena perus-viiteavain-parista
* Ristiliitos (CROSS JOIN) -> ehdot puuttuvat kokonaan, kaikki mahdoliset kobinaatiot
* Vasen ulkoliitos (LEFT OUTLER JOIN)
* Oikea ulkoliitos (RIGHT OUTER JOIN)
* Täydellinen ulkoliitos (FULL OUTER JOIN)
* Luonnollinen liitos (NATURAL JOIN)

Liitokset voidaan korvata oikean tulosjoukon (Result set) saamiseksi korvata myös sopivilla WHERE-ehdoilla, mutta liitoksia käyttämällä saadaan parempi suorituskyky.

## Ristiliitos
Jos liitosehtoa tai WHERE-ehtoja ei määritellä saadaan ristiliitos, jossa on taulujen rivimäärien tulon verran tietoja. 

```tsql
-- Liitosehdot puuttuu -> CROSS JOIN
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija, Liittyma
```

## Sisäliitos
Yleisin tyyppi, haluamme tiedot kaikista työntekijöistä, joilla on merkitty puhelinnumero `liittymä`-tauluun 


```sql
-- Sisäliitos taulujen välillä
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija INNER JOIN Liittyma ON 
Tyontekija.TyontekijaID = Liittyma.TyontekijaID
```

Taulujen määrää voi halutessaan kasvattaa määrittelemällä lisää liitosehtoja:

```tsql
-- Sisäliitos kolmen taulun välillä
SELECT Sukunimi, Etunimi, Puhelinnumero, Liittymatyyppiteksti
FROM Tyontekija INNER JOIN Liittyma ON 
Tyontekija.TyontekijaID = Liittyma.TyontekijaID
INNER JOIN Liittymatyyppi ON 
Liittyma.LiittymatyyppiID = Liittymatyyppi.LiittymatyyppiID;
```
## Vasen ja oikea ulkoliitos
Sisäliitos näyttää vain ne rivit, joissa vastikenttien arvot ovat samat. Jos tarvitaan luettelo kaikista työntekijöistä ja heidän numeroistaan, myös puhelimettomista se tehtäisiin seuraavasti:

-- Vasen ulkoliitos
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija LEFT JOIN Liittyma ON 
Tyontekija.TyontekijaID = Liittyma.TyontekijaID

SQL Server tukee muotoa `LEFT JOIN`, jolloin `OUTER`-sanan voi jättää pois. Koska koodissa `Työntekijä`-taulu on `Liittymä`-taulun vasemmalla puolella, käytetään `LEFT JOIN`-liitosta.

## Luonnollinen liitos
SQL Server ei tue luonnollista liitosta. Joissakin muissa SQL-murteissa, (esim. PostgreSQl) se on tuettu. Jos tauluissa on saman nimisiä sarakkeita, niistä tulee automaattisesti sisäliitosta vastaava ehto:

```sql
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija NATURAL JOIN Liittyma
```
Luonnolisen liitoksen käyttämistä pidetään yleisesti huonona ohjelmointitapana.
