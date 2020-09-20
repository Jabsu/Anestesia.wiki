# Komponentit

## feedgasm.py 
Nuuskii Internetin syövereiden vuolaita virtoja ja poimii näistä uusimmat julkaisut halutuille kanaville määritetyissä intervalleissa.

Tuetut virrat:
 - Helsingin Sanomien sarjakuvasivut
 - ATOM (hyödyllinen esim. bottipäivityksien seurantaan)
 - bigbrother.fi/uutiset
 - Tulossa: RSS

<details>
<summary>Konfigurointi</summary>

```
# SQLite-tietokannan nimi
FEEDGASM_DATABASE = 'mods/feedgasm/feedgasm.db'

# Syötekohtaiset asetukset (syötteen nimi = taulun nimi tietokannassa):

# Pakolliset:
#  - channels: spämmäyskanavat pilkulla eroteltuina
#  - url: sivu, jota kaavitaan
#  - method:
#    - hsc = Helsingin Sanomien sarjakuvat
#    - bbu = bigbrother.fi-sivuston uutiset
#    - atom = ATOM-syötteet
#    - nel = Nelosen ohjelmakohtaiset uutiset
#    - rss = RSS-syötteet

# Lisäasetukset:
#  - interval: tarkistusintervalli minuuteissa (default: 60)
#  - hours: tehdään tarkistus vain näinä tunteina ([0,1,2,...])
#  - days: tehdään tarkistus vain näinä päivinä ('ma','ti','ke',...)
#  - row_limit: rivien maksimimäärä tietokannassa (default: rajaton)
#  - spam_max: haettavien ja spämmättävien julkaisujen maksimimäärä per kerta (default: 10)
#  - image: upotekuva (0 = ei kuvaa, 1 = thumbnail, default: 2 = iso kuva)
#  - req_image: kuva on pakollinen (default: False)
#  - color: embedin reunan väri 0x-etuliitteisenä heksadesimaalina (default: satunnainen)
#  - show_desc: näytä kuvaus (meta description, default: True)

FEEDS = {
    'Fingerpori': {
        'channels': '531498094597111814',
        'method': 'hsc', 
        'url': 'https://www.hs.fi/fingerpori/', 
        'interval': 60, 
        'hours': [8,9,10,11,12,13],
        'days': ['ma','ti','ke','to','pe','la'],
        'color': '0x964b00',
    },
    'Big Brother': {
        'channels': '218529352617426944',
        'method': 'bbu',
        'url': 'https://www.bigbrother.fi/uutiset/',
        'interval': 10,
        'color': '0xFF1493',
    },
    'Anestesia': {
        'channels': '469776246750969856',
        'method': 'atom',
        'url': 'https://github.com/Jabsu/Anestesia/commits/master.atom',
        'image': 0,
        'interval': 15,
        'color': '0x2ECC71',
    }
}
```
</details>


## triggers.py - tulossa
Aseta regex-triggereitä, joihin botti reagoi (satunnaisella) emojilla, kuvalla/GIF:illä tai tekstillä listasta tai tiedostosta (lokaali/url).

Sisältää myös regex-substituutti-toiminnon, jolla voi käskyttää bottia oksentamaan läheisestä keskusteluhistoriasta löytyviä rivejä muokattuina.
```
s?regex?substituutti?x

 ? = mikä tahansa erotinmerkki, paitsi A-Z, välilyönti tai / 
 x = optionaalinen parametri (g = muuta kaikki osumat, i = kirjainkoosta riippumaton)
```

<details>
<summary>Konfigurointi</summary>

Se on helppoa.
</details>