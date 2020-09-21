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

```python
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


## triggers.py
Aseta regex-triggereitä, joihin botti reagoi (satunnaisella) emojilla, kuvalla/GIF:illä tai tekstillä listasta tai tiedostosta (lokaali/url).

Sisältää myös regex-substituutti-toiminnon, jolla voi käskyttää bottia oksentamaan läheisestä keskusteluhistoriasta löytyviä rivejä muokattuina.
```
s?regex?substituutti?x

 ? = mikä tahansa erotinmerkki, paitsi A-Z, välilyönti tai / 
 x = optionaalinen parametri (g = muuta kaikki osumat, i = kirjainkoosta riippumaton)
```

<details>
<summary>Konfigurointi</summary>

```python
# ---------------------------------------------------------------------------------------------------------
# triggers.py
# ---------------------------------------------------------------------------------------------------------

# Regex-triggeriasetukset
# 
# TRIGGERS-asetuksen rakenne: 
# {
#    'server_id_1, server_id_2': {
#        'regex_trigger_1': [ # Mikäli rivejä/toimintoja on useita, arvotaan näistä yksi
#            'tekstirivi',
#            'TOIMINTO=toiminto',
#        ],
#        'regex_trigger_2': [
#            ...    
#        ],  
#    },
#    'server_id_1, server_id_3': { # Sama serveri voi olla tarvittaessa useassa eri triggerinipussa
#        ...
#    },
# }
#
#
# Toimintokytkimet:
# - FILE: satunnainen rivi tekstitiedostosta (lokaali tai URL)
# - REACT: botti reagoi emojilla (custom-emojit :aliaksella:, muutoin unicodena*)
# - EMBED: kuva/GIF
#
#  * Unicode-emojin saat kirjoittamalla Discordissa \:emoji:
#
# Tekstiriveissä käytettävät muuttujat (esim. '%NICK%, olipa kauniisti sanottu'):
# - %NICK% = nimimerkki ilman mentionia
# - %MENT% = nimimerkki @mentionina
#

TRIGGERS = {
    '217544751639953409': {
        '(^|[^a-ö])tissit': [
            'REACT=♥',
            'REACT=:dolan:',
        ],
        'satunnainen sananlasku': [
            'FILE=http://hupidomain.fi/tekstitiedosto1.txt',
            'FILE=/home/nakke/txt/tekstitiedosto2.txt',
        ],
        '^<@\w+> on \w+($|\.)': [
            '%MENT%, sinä se vasta oletkin.',
        ],
        'kysymys': [
            'Onko olemassa palavaa vettä?',
            'Kuka keksi rakkauden?',
            'Muistaako kukaan sitä veristä miestä silloin Marjaniemessä?',
            'Kuka murhasi Kyllikki Saaren?',
            'Miks kaikki kaunis on niin naiivia?',
        ],
        '^nii[.!]?$': [
            'REACT=😱',
            'REACT=🙀',
            'REACT=:ohhuh:',
            'REACT=:ohhuh2:',
            'REACT=:ohhuh3:',
            'REACT=:ohhuh4:',
        ],
        '^e$': [
            'REACT=:screamy:',
            'REACT=:ohhuh:',
            'Hesus miten jäykkä.',
        ],
        '^hmm([.]+|)$': [
            'REACT=:thonk:',
            'Mitäs mietit?',
        ],
        '^!eta \w+': [
            'Soon™ :nakke:',
        ],
        '([^a-z]|^)allu([^a-z]|$)': [
            'EMBED=https://dl.dropboxusercontent.com/s/qanomnbj0jnqyxe/allu.png',
            'EMBED=https://dl.dropboxusercontent.com/s/6dfodphx99z0xb5/allu2.png',
            'EMBED=https://dl.dropboxusercontent.com/s/w4wyswl3gnksixy/allu3.png',
            'EMBED=https://dl.dropboxusercontent.com/s/xb3cmzaagw32u27/allu4.jpg',
        ],
        '(([^a-ö]|^)vit(tu|ut|un)|saatana|perkele|hele?vet|jumalaut)': [
            'REACT=🤗',
        ],
    },
}

# Embedien reunaväri (0x-alkuinen heksadesimaali, jätä tyhjäksi jos haluat satunnaisen värin)
TRIGGER_EMBED_COLOR = ''

# Botti heittäytyy kirjoitustilaan tekstuaalisten reaktioiden kohdalla
SIMULATE_HUMANS = True

# Botin kirjoitusvauhti (sekuntia per merkki)
SECS_PER_CHAR = 0.1

# Regex-rivimuokkaus käytössä 
REGSUBS = True

# Käydään läpi tämä määrä viimeisimpiä rivejä regex-muokkausta yrittäessä
REGSUBS_HISTORY_LIMIT = 100

# Ohitetaan botin omat rivit regex-muokkausta yrittäessä
REGSUBS_SKIP_BOT = True
```
</details>