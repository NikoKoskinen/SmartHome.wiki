Suurille käyttäjäjoukoille tarkoitetuissa sovelluksissa on tärkeää huolehtia siitä, että kaikki käyttäjäryhmät pystyvät käyttämään sovellusta. Suunnittelussa huomioidaan tyypillisesti näkövammaiset sekä motorisista ongelmista kärsivät käyttäjät. Selainten sovelluskehitystyökaluissa on on nykyisin hyvät työkalut saavutettavuuden (accessibility) testaamiseen. Chrome- ja Edge-selaimista löytvällä Lighthouse-työkalulla voidaan tehdä laaja-alainen käyttettävyys- (availability) ja saavutettavuustestaus. Myös Figman laajennuksista (plugin) löytyy saavutettavuustestaukseen soveltuvia työkaluja.

## Näkövammaisten huomiointi
Sivuston tai sovelluksen suunnittelua varten on luotu joukko sääntäjä, joita noudattamalla heikkonäköiset pystyvät käyttämään sivustoa tai sovellusta. Riittävä kirjasinkoko ja kontrasti ovat perusvaatimus, joka on helppo toteuttaa ja testata. Sokeat ja vaikemmin näkövammaiset pystyvät käyttämään sovellusta, jos sen rakenteessa ja koodissa on huomioitu lukulaitteen (screen reader) vaatimukset. Kuvat ja painikkeet tms. käyttöliittymäelementit varustetaan tekstitunnisteilla, joiden avulla lukuohjelma osaa kertoa, mitä koneen ruudulla on ja mikä on elementtien tarkoitus. Seuraavassa esimerkissä on tyypillinen tilanne: suunnittelija haluaa ilmaista värien avulla milloin sähkö on kallista, halpaa tai normaalihintaista.

![](https://user-images.githubusercontent.com/24242044/262058018-17076f8d-f360-449d-8be0-7501397ff8d9.png)

Selainlaajennuksella suunnitelma on muutettu värisokean näkemään muotoon, jolloin huomataan, että pelkkä väri ei ole riittävä ilmaisemaan tilannetta, eikä luettavuuskaan ole puuttuvan kontrastin vuoksi riittävä.

![](https://user-images.githubusercontent.com/24242044/262058299-b85c76fa-99cb-419e-b085-5d19eb0beb54.png)

Värien muutoksella ja lisäteksteillä tilannetta saadaan parannettua huomattavasti.

![](https://user-images.githubusercontent.com/24242044/262061131-0dff765d-f396-4e8a-8527-8a325a3cf9e0.png)
