# Lost Seamen · Pohjalasti

**[Pelaa selaimessa](https://omaquu.github.io/lost-seamen/)** · Versio 6.3 · 1–4 pelaajaa · Suomi

Sukellusvene Särki etsii tutkimusalus Keloa Europa-kuun jään alta. Etsi hylky pohjavalolla, keskitä koukku ja nosta lasti ennen paluuta. Painekuoren vaurioissa veden kulkureitti ratkaisee, mitkä kannet pysyvät kuivina.

![Särki pelin valikossa](preview.jpg)

## Ensimmäinen nosto

1. Valitse **Pohjalasti**. Aloitat ruorissa pohjakamera päällä. **W/S** säätää moottoritehoa, **välilyönti** jarruttaa. Pysähdy ajoissa: alus liikkuu vielä jarrutuksen alkaessa.
2. **J/L** siirtää alusta sivulle, **Q** nostaa ja **Z** laskee. Keskitä lasti ja laskeudu 22 metrin vaijerin ulottuville. Paina **C**. Voit perua laskun samalla näppäimellä.
3. Kun lasti on kyydissä, sulje kamera painamalla **O**. Nouse 100 metriin ja aja vihreän poijun luo.

## Sisällä

**E** irrottaa ruorista ja käyttää laitteita. Liiku **WASD** ja katso hiirellä. **M** avaa kansikartan, **F** sytyttää lampun ja **Esc** avaa valikon. **R** nollaa vuoron kapteenina. Kokeile vuotoharjoitusta tai valitse tehtävä B3:n pöydältä. Pidä **E** painettuna paineovella. Tikkailla **J** vaihtaa yläluukun ja **L** alaluukun asentoa. Vihreä merkkivalo tarkoittaa pientä paine-eroa, ei että luukku on auki. Tartu tikkaisiin **E**:llä, kiipeä **W/S** ja irrota ote kannella välilyönnillä.

## Kaveripeli ja ääni

Luo kaveripeli ja anna kutsukoodi vain pelikavereille. Muut valitsevat **Liity**. Moninpeli tarvitsee verkon, PeerJS-signaloinnin ja toimivan WebRTC-yhteyden. Isäntä ylläpitää pelitilaa. Verkkopeli jatkuu valikossa. Seinäradion luona **U** pohjassa lähettää puhetta muille pelaajille isännän välityksellä, **K** kuittaa työn. Mikrofoni on valinnainen ja vaatii selaimen luvan. Peli ei tallenna puhetta.

## Tekniikka ja paikallinen käynnistys

Käytä tietokoneella ajantasaista Chromea tai Edgeä ja laitteistokiihdytystä. Three.js käyttää WebGPU:ta tai WebGL 2:ta. Mallit, materiaalit ja äänet syntyvät ohjelmallisesti. Asetuksissa on kevyempi grafiikkatila. Tämä repositorio sisältää vain pelattavan selainversion, ei kehitysprojektia. Lataa `index.html` ja avaa se selaimessa yksinpeliä varten. [Kirjastojen lisenssit](THIRD-PARTY.txt).
