# Collegio-plugins

Deze repository bevat de plugins voor [Collegio](https://collegio-app.github.io/collegio-plugins/). Hier vind je thema's en uitbreidingen die door studenten zijn gemaakt en gedeeld.

**Plugins bekijken:** https://collegio-app.github.io/collegio-plugins/

Je kunt plugins ook rechtstreeks vanuit Collegio installeren via Plugins › Ontdekken.

Collegio zelf download je op [de winkelpagina](https://collegio-app.github.io/collegio-plugins/#downloaden) of onder [Releases](https://github.com/collegio-app/collegio/releases). Het is gratis en werkt op Windows 10 en 11.

## Plugins

Er zijn twee soorten plugins:

- **Instellingen-plugins** – Denk aan thema's, samenvattingsstijlen en meldingsregels. Deze plugins voeren geen eigen code uit en worden automatisch gecontroleerd.
- **Code-plugins** – Plugins die eigen code bevatten. Deze worden eerst nagekeken voordat ze beschikbaar komen voor andere gebruikers. Na goedkeuring krijgen ze het label **Nagelezen**.

Opnames en transcripten blijven altijd op de computer van de student. Deze worden niet naar de winkel of pluginmakers verstuurd.

## Zelf een plugin maken

Iedereen kan een plugin maken en publiceren. Zo werkt het:

1. Lees eerst [PLUGINS.md](PLUGINS.md) voor de documentatie.
2. Vraag [ontwikkelaarstoegang aan](../../issues/new?template=ontwikkelaar.yml). Je ontvangt een persoonlijke sleutel waarmee je de ontwikkelaarsmodus in Collegio kunt inschakelen.
3. Maak je plugin via Plugins › Ontwikkelen in Collegio en klik op **Publiceren**.

Collegio controleert vervolgens je plugin en maakt het pluginpakket aan. Dit pakket zet je zelf als release in je eigen repository. Daarna opent Collegio automatisch een ingevulde [aanmelding](../../issues/new?template=plugin.yml), die je alleen nog hoeft in te dienen.

## Beheer en controle

De pluginwinkel gebruikt een paar controles om te voorkomen dat er ongewenste of aangepaste plugins worden geïnstalleerd.

- `index.json` bevat de lijst met beschikbare plugins. De beheerder ondertekent deze lijst met `index.json.sig`. Collegio toont het label **Nagelezen** alleen wanneer de handtekening geldig is.
- Elk pluginpakket heeft een eigen SHA-256-controlecijfer. Bij het installeren controleert Collegio of het pakket overeenkomt met dit cijfer.
- Een plugin die misbruik maakt van deze mogelijkheden kan worden verwijderd. Ook ontwikkelaarssleutels kunnen worden ingetrokken.

Problemen of misbruik melden kan via een [issue](../../issues/new). Een beveiligingsprobleem meld je niet openbaar, maar zoals beschreven in [SECURITY.md](SECURITY.md).

## Voorwaarden en privacy

- **[Voorwaarden](VOORWAARDEN.md)** – Wat je van Collegio en de pluginwinkel mag verwachten, en wat niet.
- **[Privacyverklaring](PRIVACY.md)** – Welke gegevens er verwerkt worden, door wie, en wat je rechten zijn.
