#RojbOS

Jouko Strömmerin kasaama Linux distro, jolta löytyy kaikki tarvittava NXT:n ohjelmoinnin aloittamiseen.

##tikun luonti

[rojbOS image (levynkuva)](http://www.cs.helsinki.fi/u/strommer/rojbos/rojbos-4g-usb-image.img.gz)

- vaatii 4GB tai suuremman USB-tikun
- image on pakattu (.gz)

---

**Imagen kirjoittaminen tikulle käytännöllisesti katsoen tuhoaa kaiken tikulla ennestään olevan tiedon, joten varmista ettei mitään tärkeää pyyhkiydy!**

---

###VirtualBox
- pura image
- muuta image VirtualBoxin ymmärtämään muotoon:
   `VBoxManage convertfromraw --format VDI [filename].img [filename].vdi`
- lisää VirtualBoxiin uusi kone ja käytä levynä edellisessä kohdassa luotua vdi-tiedostoa
- nyt voit ajaa RojbOS:a virtuaalikoneessa

###Windows (ei testattu)
- pura image (7-zip, winrar tms.)
- lataa RawWrite for Windows (http://www.chrysocome.net/rawwrite) tai Rawrite32
  (http://www.netbsd.org/~martin/rawrite32/) tai vastaava
- kirjoita .img-tiedosto tikulle rawrite-ohjelmalla (VARMISTA OIKEA ASEMANIMI)
- tikku on toivottavasti valmis

###Linux
- aseta tikku koneeseen ja tarkista sen laitenimi (esim. cat /proc/partitions,
  katso kokoja), esim. sdg (muttei sdg1, joka viittaa osioon) HUOM: VARMISTA
  OIKEA LAITENIMI TAI SAATAT ESIM. TUHOTA KOVALEVYSI SISÄLLÖN
- jos tikun osio mountataan automaattisesti, unmounttaa se (Ubuntussa helpointa
  yleensä: sudo umount /media/<TAB>)
- seuraavat komennot olettavat että tikun laitenimi on "sdg"
- sudo time dd if=rojbos-uusitikku.img of=/dev/sdg
- sudo sync
- tikku on valmis

###OSX
- en ole kokeillut mutta uskoisin linux-ohjeen toimivan melko pitkälti kunhan
  käyttää OSX:n laitenimiä

##Boottaaminen
- tikun käyttämiseksi se pitää tökätä kiinni ja käynnistää kone uudestaan niin,
  että se käynnistyy USB-tikulta
- asetukset ovat konekohtaisia mutta useimmiten samankaltaisia
- kun kone on käynnistymisensä alkuvaiheilla, voidaan painaa erityisiä nappeja
  jotta päästään säätämään näitä asetuksia
- koneen käynnistyessä yleensä näkyy ohjetekstit millä napilla tapahtuu mitäkin
- usein ns. "quick boot menu" tai "boot menu" tai vastaava, jolla voidaan
  valita miltä laitteelta tällä käynnistyksellä ladataan käyttöjärjestelmä,
  tapahtuu painamalla joko F12 ja F9 (painele toistuvasti kunnes jotain on
  tapahtunut)
- toinen vaihtoehto, joskus välttämätön, on mennä BIOS-asetuksiin
  ("Setup"/"BIOS Setup"), usein painelemalla F2, DEL tai ESC -näppäimiä ja
  asettamalla käynnistysasetuksista ("Boot"/"Boot Order"/"Boot Priority")
  USB-laite kovalevyn edelle
- joillain koneilla on merkitystä sillä, millä hetkellä tikku on kytketty
  kiinni: jos kone ei tunnu tunnistavan tikkua, koita irrottaa ja kytkeä se
  uudestaan kiinni ja buutata kone


##Käyttö
- ÄLÄ IRROTA TIKKUA KESKEN SEN KÄYTTÄMISEN!!! Seurauksena voi olla omien
  muutosten korruptoituminen.
- anna tikulle aikaa - kaikki tikut eivät ole nopeita ja joskus joutuu
  odottelemaan
- jos epäilet että muutostiedostosi on korruptoitunut (ilmenee yleensä eclipsen
  sekoiluna ja jumituksena), voit käynnistää tikun live-tilaan ja kirjoittaa
  "fixpersist" niin tiedostolle (ext2) ajetaan tarkistus
- OTA VARMUUSKOPIOITA KOODITIEDOSTOISTA TAI KÄYTÄ VERSIONHALLINTAA,
  muistitikuilla on tapana tulla kohdelluksi kaltoin tai kadotetuiksi

##Duplikaatio
- tikun voi live-tilaan buutattuna kloonata ylläolevilla Linux-ohjeilla, mutta
  if=-parametriin laitetaan alkuperäisen tikun laitenimi, esim /dev/sda (huom.
  mahdolliset muutokset, omat tiedostot yms. kloonataan myös)


[Lähde](http://www.cs.helsinki.fi/u/strommer/robo13/yleiset/rojbos-tikku.txt)

#LejOS

[LejOS](http://www.lejos.org/) on pieni Java virtuaalikone, mikä pyörii NXT:llä. Kurssilla suositellaan LejOS:n ja Javan käyttöä robotin ohjelmoinnissa. RojbOS:sta löytyy valmiiksi asennettuna työkalut LejOS:ia varten, mikä säästää paljon aikaa työkalujen säätämiseltä varsinaisen työn tekemiseen.

LejOS:n API:n dokumentaation löytää [TÄÄLTÄ](http://www.lejos.org/nxt/nxj/api/index.html). 