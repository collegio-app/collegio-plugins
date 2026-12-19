# Plugins maken voor Collegio

Deze handleiding legt uit hoe je plugins voor Collegio maakt, aanpast en publiceert.

Een plugin bestaat uit een map met daarin een `plugin.json` en eventueel andere bestanden. De huidige pluginversie is **1.0**.

## Soorten plugins

Er zijn twee soorten plugins:

|                     | Instellingen-plugin                                           | Code-plugin                                                                                                         |
| ------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Wat bevat het?**  | Thema's, samenvattingsstijlen, meldingsregels en instellingen | Alles wat een instellingen-plugin kan, plus Python-code (`plugin.py`)                                               |
| **Voert code uit?** | Nee                                                           | Ja                                                                                                                  |
| **Delen**           | Iedereen kan hem maken en delen                               | Iedereen kan hem maken, maar hij wordt alleen geladen als hij **Nagelezen** is of in je eigen ontwikkelmap staat |

Code-plugins worden eerst nagekeken voordat ze in de winkel beschikbaar komen. Na goedkeuring krijgen ze het label **Nagelezen**.

## plugin.json

Iedere plugin heeft een `plugin.json`. Hierin staan onder andere de naam, versie, maker en het soort plugin.

Een voorbeeld:

```json
{
  "id": "jan.donker-thema",
  "naam": "Donker",
  "versie": "1.0.0",
  "soort": "thema",
  "beschrijving": "Een rustig donker thema voor 's avonds.",
  "maker": { "naam": "Jan Jansen", "github": "janjansen" },
  "collegio": ">=1.0",
  "icoon": "icoon.png",
  "rechten": [],
  "privacy": { "stuurt_naar": [] }
}
```

De velden:

- `id`: unieke naam van je plugin, in de vorm `maker.naam`. Gebruik kleine letters, cijfers en streepjes. Deze naam verandert niet meer nadat je plugin is aangemaakt.
- `versie`: de huidige versie, bijvoorbeeld `1.0.0`. Verhoog deze bij iedere publicatie. Collegio doet dit automatisch wanneer je op **Publiceren** klikt.
- `soort`: `thema` of `uitbreiding`.
- `collegio`: geeft aan met welke versies van Collegio je plugin werkt. Bijvoorbeeld `>=1.0` of `1.x`.
- `icoon` (optioneel): een PNG- of SVG-bestand in je pluginmap. Een formaat van 128 × 128 pixels wordt aanbevolen.
- `plek` (optioneel): gebruik `koppelingen` als de instellingen van je plugin onder Instellingen › Koppelingen moeten verschijnen, bijvoorbeeld bij een Moodle-koppeling. Laat dit veld weg als ze gewoon onder Plugins horen.

## Rechten

Geef in `rechten` aan wat je plugin nodig heeft. De student ziet deze rechten voordat de plugin wordt geïnstalleerd.

| Recht                 | Waarvoor wordt het gebruikt?                                                           |
| --------------------- | -------------------------------------------------------------------------------------- |
| `netwerk`             | Maakt verbinding met internet. Vermeld de gebruikte domeinen in `privacy.stuurt_naar`. |
| `inloggen`            | Opent een inlogvenster voor een website.                                               |
| `bestanden_lezen`     | Leest collegemateriaal en samenvattingen.                                              |
| `bestanden_schrijven` | Voegt bestanden of samenvattingen toe.                                                 |
| `planning`            | Leest of wijzigt de planning.                                                          |
| `meldingen`           | Toont Windows-meldingen.                                                               |
| `claude`              | Geeft Claude extra gereedschap via eigen tools.                                        |

Vraag alleen de rechten aan die je plugin daadwerkelijk nodig heeft.

### Privacy

**Opnames en transcripten verlaten nooit de computer van de student.**

Plugins die opnames of transcripten naar buiten sturen, krijgen het label **Nagelezen** niet en worden uit de winkel verwijderd.

## Instellingen-plugins

Instellingen-plugins voeren geen eigen code uit. Ze kunnen onder andere een thema, samenvattingsstijlen, meldingsregels en eigen instellingen bevatten.

### Thema's

Een thema stel je in via het veld `thema` in `plugin.json`:

```json
"thema": {
  "kleuren": {
    "accent": "#00796b",
    "accent-donker": "#00594f",
    "accent-licht": "#e0f2f1",
    "bg": "#f6f7f7"
  },
  "donker": false,
  "css": "thema.css"
}
```

De beschikbare kleuren zijn:

`accent`, `accent-donker`, `accent-licht`, `accent-rand`, `bg`, `vlak`, `zijbalk`, `tekst`, `tekst-2`, `zacht`, `zachter`, `lijn`, `lijn-sterk`, `goed`, `goed-licht`, `waarsch`, `waarsch-licht`, `fout` en `fout-licht`.

Je kunt ook een eigen `thema.css` toevoegen. Daarmee kun je de standaardopmaak verder aanpassen.

Houd rekening met het volgende:

- `@import` is niet toegestaan.
- Scripts en verwijzingen naar adressen buiten je pluginmap zijn niet toegestaan.
- Lettertypes en afbeeldingen moeten in je eigen pluginmap staan.
- Er kan maar één thema tegelijk actief zijn.

### Samenvattingsstijlen

Met samenvattingsstijlen kun je Claude op een bepaalde manier laten samenvatten. Je kunt bijvoorbeeld aangeven hoe een tentamensamenvatting of een overzicht per onderwerp eruit moet zien.

```json
"sjablonen": [
  {
    "naam": "Tentamenkaart",
    "wanneer": "bij totaalsamenvattingen",
    "tekst": "Maak per onderwerp één kaart: kernregel, vereisten, één arrest, één valkuil."
  }
]
```

De actieve stijlen worden automatisch aan Claude meegegeven wanneer het samenvattingen schrijft.

### Meldingsregels

Met meldingsregels kun je op bepaalde momenten een melding laten zien. Hiervoor heeft je plugin het recht `meldingen` nodig.

```json
"meldingen": [
  {
    "bij": "college_binnen",
    "tekst": "{vak}: {titel} staat klaar. Vat hem vandaag nog samen!"
  },
  {
    "bij": "dagstart",
    "tekst": "Goedemorgen! Kijk even wat er vandaag op je planning staat."
  }
]
```

Je kunt de volgende gebeurtenissen gebruiken:

| Gebeurtenis      | Wanneer                               | Beschikbare waarden |
| ---------------- | ------------------------------------- | ------------------- |
| `app_gestart`    | Collegio wordt gestart                | —                   |
| `dagstart`       | Collegio opent voor het eerst die dag | —                   |
| `college_binnen` | Er is een nieuw college binnengekomen | `{vak}`, `{titel}`  |
| `ophalen_klaar`  | Het ophalen van colleges is afgerond  | `{aantal}`          |
| `taak_afgevinkt` | Een taak is afgevinkt                 | `{titel}`, `{vak}`  |

Je kunt ook een voorwaarde toevoegen. Met `"als": {"vak": "Strafrecht"}` wordt de regel bijvoorbeeld alleen uitgevoerd bij gebeurtenissen waarbij `vak` de waarde `Strafrecht` heeft.

### Eigen instellingen

Wil je dat gebruikers zelf iets kunnen instellen? Voeg dan een `instellingen`-lijst toe.

```json
"instellingen": [
  {
    "sleutel": "adres",
    "type": "url",
    "label": "Canvas-adres",
    "standaard": "https://canvas.eur.nl"
  },
  {
    "sleutel": "elke_uur",
    "type": "keuze",
    "label": "Hoe vaak",
    "opties": ["1", "4", "24"]
  },
  {
    "sleutel": "stil",
    "type": "schakelaar",
    "label": "Geen meldingen 's avonds"
  }
]
```

Collegio maakt automatisch een instellingenpagina op basis van deze lijst.

De volgende typen zijn beschikbaar:

- `tekst`
- `url`
- `getal`
- `schakelaar`
- `keuze`
- `geheim`

## Code-plugins

Wil je meer doen dan met de instellingen hierboven mogelijk is? Dan kun je een code-plugin maken.

Zet in `plugin.json` het volgende:

```json
"soort": "uitbreiding",
"code": "plugin.py"
```

Je plugin moet een functie `registreer(collegio)` bevatten. Collegio roept deze functie aan wanneer je plugin wordt geladen.

Een voorbeeld:

```python
def registreer(collegio):
    collegio.log("Geladen")  # Verschijnt onder Instellingen › Activiteit

    def nieuw_college(data):
        # data bevat: vak, titel en code
        if collegio.instelling("stil"):
            return

        collegio.melding(f"{data['vak']}: {data['titel']}")

    collegio.bij("college_binnen", nieuw_college)

    @collegio.claude_tool
    def zoek_wetsartikel(wet: str, artikel: str) -> str:
        """Geeft de geldende tekst van een wetsartikel."""
        ...
```

Voor het gebruik van `collegio.melding` is het recht `meldingen` nodig. Voor eigen Claude-tools is het recht `claude` nodig. De docstring van een Claude-tool wordt gebruikt om aan Claude uit te leggen wat de functie doet.

### Beschikbare functies

Het `collegio`-object geeft je plugin toegang tot de volgende onderdelen:

| Onderdeel                        | Beschrijving                                                                             |
| -------------------------------- | ---------------------------------------------------------------------------------------- |
| `id`                             | De ID van je plugin                                                                      |
| `naam`                           | De naam van je plugin                                                                    |
| `versie`                         | De pluginversie                                                                          |
| `api_versie`                     | De versie van de plugininterface                                                         |
| `context`                        | Geeft aan of de plugin vanuit de app of Claude wordt aangeroepen (`"app"` of `"claude"`) |
| `map`                            | De map van je plugin, alleen lezen                                                       |
| `data_map`                       | De eigen opslagmap van je plugin                                                         |
| `instelling(sleutel, standaard)` | Leest een instelling                                                                     |
| `log(tekst)`                     | Schrijft een bericht naar Instellingen › Activiteit                                      |
| `melding(tekst)`                 | Toont een Windows-melding                                                                |
| `bij(gebeurtenis, functie)`      | Registreert een functie voor een gebeurtenis                                             |
| `claude_tool(functie)`           | Registreert een eigen Claude-tool                                                        |

### Een paar aandachtspunten

- Een fout in je plugin mag Collegio niet laten vastlopen. Na drie fouten wordt de plugin gepauzeerd tot de volgende keer dat Collegio wordt gestart.
- Loopt Collegio vast tijdens het laden van plugins, dan start het de volgende keer in de veilige modus. Code-plugins worden dan niet geladen.
- Schrijf bestanden alleen naar `collegio.data_map`. De eigen pluginmap is alleen bedoeld om bestanden te lezen.
- Functies die op gebeurtenissen reageren, draaien op de achtergrond. Houd ze daarom kort en laat ze niet onnodig lang bezig zijn.

### Wat nog niet beschikbaar is

De volgende onderdelen zijn gepland voor pluginversie **1.1**:

- Eigen bronnen, zoals Moodle en Brightspace.
- Roosters.
- Transcriptiemotoren.
- Dashboardkaarten.

Deze onderdelen worden op dezelfde manier geregistreerd als de bestaande pluginfuncties.

## Ontwikkelen en publiceren

Je kunt plugins rechtstreeks vanuit Collegio maken en publiceren.

1. **Vraag ontwikkelaarstoegang aan.** Dit doe je via Instellingen › Ontwikkelaar. Je ontvangt een persoonlijke sleutel waarmee je de ontwikkelaarsmodus kunt inschakelen.
2. **Maak een nieuwe plugin.** Ga naar Plugins › Ontwikkelen › Nieuwe plugin. Collegio maakt een map aan in `plugins-ontwikkel/<id>` binnen je datamap.
3. **Bewerk je plugin.** Je kunt de bestanden zelf aanpassen of Claude Desktop gebruiken. In de ontwikkelaarsmodus krijgt Claude toegang tot de volgende tools:
   - `plugin_handleiding`
   - `plugin_lijst`
   - `nieuwe_plugin`
   - `plugin_lees`
   - `plugin_schrijf`
   - `plugin_controleer`

   Claude kan hiermee je plugin bekijken en aanpassen, maar heeft alleen schrijftoegang tot je pluginmap. Collegio zelf blijft buiten bereik.
4. **Test je plugin.** Klik op **Herladen** om de wijzigingen in te laden.
5. **Publiceer je plugin.** Klik op **Publiceren**. Collegio controleert de plugin, verhoogt de versie, maakt het pakket en berekent het controlecijfer. Daarna wordt de aanmelding voor de pluginwinkel geopend. Upload het pakket als release naar je eigen GitHub-repository en dien de aanmelding in.
6. **Publiceer updates op dezelfde manier.** Instellingen-plugins worden automatisch gecontroleerd. Code-plugins worden eerst nagekeken voordat ze het label **Nagelezen** krijgen.

Na goedkeuring verschijnt je plugin in de winkel en kunnen andere Collegio-gebruikers hem installeren.
