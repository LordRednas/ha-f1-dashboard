# 🏎️ F1-dashboard voor Home Assistant

Een Formule 1-dashboard voor Home Assistant met:

- een **kalender** met alle winnaars van het seizoen
- **WK-stand** en een **titelstrijdgrafiek**
- **seizoensstatistieken**
- **live timing tijdens elke sessie**, in een blok dat alleen verschijnt als er een sessie bezig is
- een **vlagbanner**
- **tv-verlichting die meekleurt met de vlaggen**

Na elke sessie wordt de live-telemetrie automatisch uit de database gewist, zodat die niet volloopt.

Gebouwd op de [F1 Sensor](https://github.com/Nicxe/f1_sensor)-integratie van Nicxe en [button-card](https://github.com/custom-cards/button-card).

![Dashboard-overzicht](images/dashboard-overzicht.jpg)

---

## ✨ Wat zit erin

### Seizoen & standen
| | |
|---|---|
| **Kalender** | Alle races met vlag en winnaar (in teamkleur), plus de volgende race in het rood |
| **Volgende race** | Gloeiende circuitkaart, countdown, alle sessietijden en de lokale tijd op het circuit |
| **WK-podium** | Top 3 met startnummer in teamkleur en een kampioensmelding als het WK beslist is |
| **Titelstrijd** | Grafiek met de punten per ronde van de top 6 |
| **Seizoen in cijfers** | Zeges, podiums, poles, gemiddelde finishpositie en uitvalbeurten |
| **Teamgenoten** | Wie finisht het vaakst vóór zijn teamgenoot? |
| **Coureurs & constructeurs** | Volledige stand. Nederlandse coureurs worden oranje uitgelicht 🇳🇱 |
| **Laatste race** | Podium plus P4 t/m P10 met tijdsverschillen |

![Standen](images/dashboard-standen.jpg)

### Live tijdens een sessie
Het live-blok verschijnt alleen als `sensor.f1_session_status` op `pre`, `live`, `suspended` of `break` staat. Het gebruikt de officiële `custom:f1-sensor-card` met de modules **timing**, **race control** en **strategie**.

![Live timing met groene vlag](images/live-timing-groen.jpg)

![Live timing met safety car](images/live-timing-safety-car.jpg)

![Race control](images/race-control.jpg)

### Vlagbanner
Een balk over de volle breedte met het rondenummer erbij. Bij geel, SC, VSC en rood knippert hij.

![Vlagbanners](images/vlagbanners.png)

### TV-verlichting volgt de vlaggen 💡
| Vlag | Verlichting |
|---|---|
| 🟡 Geel / 🚨 SC / ⚠️ VSC | geel pulserend |
| 🔴 Rood | rood pulserend |
| 🟢 Groen (start of herstart) | 4 seconden vol groen |
| Daarna | terug naar **precies** de stand van daarvoor, ook als de lampen uit stonden |

Staat **"Geen spoilers"** (`switch.f1_no_spoiler_mode`) aan, dan reageren de lampen niet. Zo verklapt je woonkamer niks als je de race later terugkijkt.

### Database blijft schoon 🧹
De automatisering `F1 – Live-telemetrie wissen na sessie` wist 15 minuten na het einde van elke sessie de recorder-geschiedenis van alle live-sensoren. Standen en uitslagen blijven gewoon staan.

---

## 📦 Vereisten

| Wat | Waarom |
|---|---|
| Home Assistant 2025.x of nieuwer | dashboard met secties en zichtbaarheidsvoorwaarden |
| [F1 Sensor](https://github.com/Nicxe/f1_sensor) (HACS) v6.3+ | alle F1-data en de live-kaart |
| [button-card](https://github.com/custom-cards/button-card) (HACS) | de zelfgebouwde kaarten |
| Gratis Formula 1-account + [F1TV Token Helper](https://nicxe.github.io/f1_sensor/help/f1tv-token-helper) *(optioneel)* | replays van eerdere races. Teamradio en pitstops werken live alleen met F1TV Pro |

---

## 🛠️ Installatie

1. **F1 Sensor instellen.** Ga naar Instellingen → Apparaten & diensten → F1 Sensor → Configureren.
   - Vink **"Live F1 API inschakelen"** aan. Zonder dit vinkje komt er geen live data binnen.
   - Zet de sensoren aan die je wilt gebruiken. Nodig zijn in elk geval: *Session status, Track status, Safety car, Race lap count, Current session, Driver positions, Race control, Season results, Driver/Constructor standings, Last race results, Next race* en *Current season*.
2. **Helpers aanmaken.** Neem [`helpers/helpers.yaml`](helpers/helpers.yaml) over, of maak ze aan via de UI.
3. **Automatiseringen en scripts** uit [`automations/`](automations) en [`scripts/`](scripts) toevoegen.
   - Pas de lampen in `f1_tv_verlichting_vlaggen.yaml` aan naar je eigen lampen.
4. **Dashboard.** Open je dashboard en ga naar ✏️ → ⋮ → *Raw configuration editor*.
   - Zet de inhoud van [`dashboard/button-card-templates.yaml`](dashboard/button-card-templates.yaml) op het hoogste niveau, naast `views:`.
   - Voeg de view uit [`dashboard/f1-view.yaml`](dashboard/f1-view.yaml) toe onder `views:`.
   - Gebruik je geen thema "Frosted Glass Dark Lite", haal dan de regel `theme:` weg of vervang hem door je eigen thema.

---

## 🧪 Testen zonder te wachten op een race

| Hulpmiddel | Wat het doet |
|---|---|
| **Testvlag** (`input_select.f1_testvlag`) | Kies een vlag en de banner en lampen reageren meteen, met een "TEST"-label erbij. Zet hem op *Uit* voor de echte data |
| **Testronde** (`script.f1_testronde`) | Speelt in ±90 seconden een nep-race af: groen → geel → SC → VSC → geel → rood → groen → finish |
| **Replay** | Laad een echte race via de replay-knoppen van F1 Sensor (gratis F1-account nodig) |
| **Vlaggen scannen** (`script.f1_replay_vlaggen_scannen`) | Loopt door een geladen replay en schrijft per minuut de vlagwissels naar `input_text.f1_replay_scan`, zodat je direct naar de spannende momenten kunt springen |

Voorbeeld van een scan, Azerbeidzjan 2026:
```
4:groen 58:geel 59:sc 72:geel 73:sc 79:groen 81:geel 82:groen 101:geel 102:finish
```

---

## 📁 Structuur

```
dashboard/
  f1-view.yaml                 # de F1-view (sections, 3 kolommen)
  f1-view.json                 # dezelfde view + templates als JSON
  button-card-templates.yaml   # gedeelde stijl en helpers (teamkleuren, vlaggen)
helpers/helpers.yaml           # testvlag, vlaglampen-status, scan-tekst, sensor.f1_vlag
automations/
  f1_tv_verlichting_vlaggen.yaml
  f1_live_telemetrie_wissen.yaml
scripts/
  f1_testronde.yaml
  f1_replay_vlaggen_scannen.yaml
images/                        # screenshots
```

---

## 🙏 Credits

- [Nicxe/f1_sensor](https://github.com/Nicxe/f1_sensor): de integratie en live-kaart waar alles op draait
- [custom-cards/button-card](https://github.com/custom-cards/button-card)
- Vlaggen via [flagcdn.com](https://flagcdn.com)

*Dit project heeft niets te maken met Formula 1, de FIA of de teams. Formula 1 en F1 zijn handelsmerken van Formula One Licensing B.V.*
