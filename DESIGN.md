# Vormgeving van porrey.nl

Vastgelegd op 1 januari 2027, na de toegankelijkheids- en vormgevingstoets.
Dit bestand beschrijft wat er **is**, niet wat er ooit zou moeten komen. Staat
hier iets anders dan in de code, dan is de code leidend en hoort dit bestand
bijgewerkt te worden.

---

## 1. De kern in één alinea

Racinggroen en messing, een smalle schreefloze kopletter en een rustige
broodtekst, ruime witte kaarten met zachte hoeken, en eigen tekeningen in
plaats van voorraadplaatjes. De site is tweetonig: een lichte en een donkere
stand, allebei volwaardig. Alles wat een lezer moet kunnen onderscheiden,
wordt naast kleur ook met vorm of woorden onderscheiden.

## 2. Twee kleurwoordenboeken voor één palet

Dit is het belangrijkste dat hier vastgelegd moet worden, want het is de bron
van de fout van 1 januari 2027.

De **hoofdpagina** en het **stamboomdeel** gebruiken hetzelfde palet, maar met
andere namen en een andere techniek:

| | hoofdpagina (`index.html`) | stamboom (`stamboom/index.html`) |
|---|---|---|
| techniek | twee blokken, licht en donker apart | één blok met `light-dark()` |
| achtergrond | `--bg` | `--bg` |
| broodtekst | `--fg` | `--ink` |
| gedempte tekst | `--muted` | `--mute` |
| donkergroen vlak | `--racing`, `--racing-2` | `--sea` |
| groen als tékst | *(niet gebruikt)* | `--seaink` |
| messing accent | `--brass` (vlak), `--brass-ink` (tekst) | `--brass`, `--lion` |
| kaart | `--card` | `--card` |
| lijn | `--line` | `--line` |

**Regel:** een nieuwe kleur komt er niet bij zonder dat hij in beide
woordenboeken een plaats krijgt, of zonder dat hij bewust tot één pagina
beperkt blijft. Twee namen voor één kleur is te verdragen; twee kleuren onder
één naam niet.

### De waarden

Licht, daarna donker.

```
--bg      #f2f3f0   #0d1411
--ink/fg  #16201b   #e9ede9
--mute    #5d6862   #9aa69f
--card    #ffffff   #141d19
--line    #dde1db   #25322b
--sea     #1a3a2d   #1d3a2d      alleen als VLAK
--seaink  #1a3a2d   #8fcfac      alleen als TEKST
--seabar  #3f8762   #5aa37e
--sea2    #e4ebe6   #1b2621
--lion    #8a6620   #d6af5c
--brass   #c49a3e   #d6af5c
```

Motorkleuren op de hoofdpagina, licht en donker:

```
--bike-blue    #24467f   #527cca
--bike-red     #a12e2a   #d36960
--bike-silver  #7d858c   #6c757c
```

## 3. Vier harde regels

Deze zijn niet van smaak maar van werking. Ze komen alle vier uit een fout die
werkelijk op de site heeft gestaan.

**1. Een kleur die tekst is, mag niet dezelfde variabele zijn als een kleur die
vlak is.** `--sea` was allebei. In de donkere stand werd hij een donkergroen
vlak — goed — en daarmee óók donkergroene tekst op een donkere achtergrond:
1,51 op 1. Vandaar de splitsing in `--sea` en `--seaink`.

**2. Elk kleurenpaar wordt in béide standen doorgerekend, niet in één.** Het
palet ziet er in de lichte stand vrijwel altijd goed uit; de fouten zitten in
de donkere. Eis: 4,5 op 1 voor gewone tekst, 3 op 1 voor grote tekst (vanaf
ongeveer 24 px of 19 px vet) en voor betekenisdragende lijnen en vlakken.

**3. Geen onderscheid op kleur alleen.** Onbewezen vakjes in de waaier zijn
gearceerd, onbewezen verbindingen zijn gestippeld, en de legenda noemt die
woorden ook uit: "gearceerd: …", "stippellijn: …". Een legendavakje van 12 px
met strepen van 3 px leest als een egale vlek en telt dus niet als onderscheid.

**4. Een focusmarkering moet op elke ondergrond werken.** Niet `outline:none`
met een gekleurde lijn, maar een lichte binnenlijn met een donkere buitenrand,
zodat hij zowel op de groene als op de zandkleurige vakjes zichtbaar is.

## 4. Letter

Eén familie voor alles: **Archivo**, met *Arial Narrow* en *Segoe UI* als
terugval. **IBM Plex Mono** voor kleine etiketten, jaartallen en kickers, altijd
met ruime letterafstand en in kapitalen.

Gewichten in gebruik: 400 brood, 500 navigatie en etiketten, 600 paneelkoppen,
700 tegels en tussenkoppen, 800 de naam in de hero.

Broodtekst 16 px met regelafstand 1,6. Leesbreedte: **ongeveer 70 tekens per
regel en nooit meer dan 80**, in de code `max-width:70ch` of een vaste breedte
die daarop uitkomt. De lopende tekst van het stamboomdeel komt op
tabletbreedte uit op 78 tekens; dat is bewust en blijft binnen de grens.
Kleine bijschriften (`.cap`) zijn 13 px en lopen zonder begrenzing snel naar
de 95, dus die dragen een eigen `max-width`.

## 5. Vorm en ruimte

Hoeken: 20 px voor grote kaarten, 16 px voor afbeeldingen, 10 px voor panelen,
8 px voor kleine blokken, 999 px voor pilletjes en ronde knoppen.

Secties 56 px boven en onder. Binnenruimte van kaarten 16 tot 22 px.
Leeskolommen: 820 px op de hoofdpagina, 860 px in het stamboomdeel, met 1240 px
als buitenste breedte.

Aanraakvlakken minstens 24 px, liefst 44. De ronde knoppen van de fotoband zijn
44 bij 44 en zijn daarmee de maatstaf.

## 6. Hoe het gecontroleerd wordt

Voor elke wijziging aan kleur of opmaak:

1. Reken de paren door in **beide** standen (het rekenscript staat in de
   werkmap van het onderzoek; het leest de variabelen uit en meldt elk paar
   onder de eis).
2. Bekijk de gepubliceerde bladzijde op **390, 550, 768 en 1440 px**, in de
   lichte én de donkere stand. 200% zoom is daarmee gedekt.
3. Meet de aanraakvlakken op 390 px, niet op het bureaublad.
4. Voor het stamboomdeel daarna de gewone keten: `node --check`,
   `pub.py`, de privacygreep, `controle.py`, `proefbank.py`, `gedcom.js`,
   `matrix.js`.

## 7. Wat nog openstaat

- De waaiersegmenten hebben geen naam die een schermlezer voorleest, en het
  middelpunt van beide waaiers is met het toetsenbord niet te bereiken.
- Op 390 px zijn 181 van de 203 waaiervakjes kleiner dan 24 px. Er is geen
  tweede weg naar een persoonskaart; de stijl `.pk` voor aantikbare namen
  staat wel in het opmaakblad maar wordt nergens toegepast.
- Het stamboomdeel mengt vaste kleurcodes met de variabelen. Dat levert nu
  geen fout op — de zes gevallen zijn nagerekend en zitten in blokken die
  bewust licht blijven of worden inline overschreven — maar het is dezelfde
  breekbaarheid die de fout van 1 januari mogelijk maakte.
