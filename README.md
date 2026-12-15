# Portfolio: Resultaatgericht handelen

Website waarin tien situaties uit het project **Spel op Maat** (HAN Green Office) met STARR laten zien hoe ik resultaatgericht handel.
De site draait op **GitHub Pages**. Alles pas je aan in gewone tekstbestanden, rechtstreeks op github.com. Je hoeft niets te installeren.

## Zo maak je hem van jezelf

1. **Fork deze repository** naar je eigen GitHub-account (knop *Fork* rechtsboven).
2. Ga in jouw repository naar **Settings → Pages**. Kies bij *Source*: **Deploy from a branch**, branch **main**, map **/ (root)**, en klik *Save*.
3. Na een paar minuten staat je site op `https://<jouw-gebruikersnaam>.github.io/<naam-van-de-repo>/`.

Elke wijziging die je opslaat (*Commit changes*) staat na ongeveer een minuut online.

## Hoe de site is opgebouwd

- **Overzicht**: cijfers, een tijdlijn van het project, de situaties per thema als klikbare kaarten, en "Wat ik meeneem".
- **Situatiepagina**: eerst een STARR-schema in één oogopslag (korte samenvatting), daaronder het volledige verhaal en het bewijs.
- **Bijlagen**: alle bewijsstukken, met links terug naar de situaties.
- **Het project**: korte uitleg over Spel op Maat.

## Welk bestand is wat?

| Bestand | Wat staat erin |
|---|---|
| `_config.yml` | Je naam, het project en de drie thema's |
| `index.html` | De homepage (cijfers en introtekst staan bovenaan) |
| `_situaties/` | Eén bestand per STARR-situatie |
| `_data/tijdlijn.yml` | De mijlpalen op de tijdlijn |
| `_data/bijlagen.yml` | De lijst met bijlagen |
| `project.md` | De pagina "Het project" |
| `assets/bijlagen/` | Schermafbeeldingen van de bijlagen (zie hieronder) |
| `assets/css/style.css` | De opmaak. Bovenaan kun je de kleuren aanpassen |
| `_layouts/` | De sjablonen van de pagina's. Hier hoef je normaal niet aan te komen |

## Een situatie bewerken

Open een bestand in `_situaties/` en klik op het potloodje. Bovenaan staat een blok tussen `---`:

```yaml
title: "Keuzes maken om het prototype op tijd af te hebben"
nr: "1.1"
thema: "1"              # 1, 2 of 3 (zie _config.yml)
volgorde: 1             # volgorde op de site
kort: "Eén zin voor op de kaart."
uitkomst: "Kort resultaat, bijv. 'Prototype af op 16 nov'"
bijzaak: true           # optioneel: toont de situatie klein op het overzicht
kern:                   # het schema in één oogopslag
  situatie: "..."
  taak: "..."
  actie: "..."
  resultaat: "..."
  reflectie: "..."
bewijs:
  - code: "1.1-A"       # moet overeenkomen met een code in _data/bijlagen.yml
    stuk: "Recapmail go/no-go 3"
    laat_zien: "Wat het bewijs laat zien"
```

Daaronder staat het volledige verhaal met de kopjes `## Situatie`, `## Taak`, `## Actie`, `## Resultaat` en `## Reflectie`. Laat die kopjes zo staan, want dan krijgen ze automatisch hun gekleurde letter.

- **Nieuwe situatie?** Kopieer een bestaand bestand, geef het een nieuwe naam en pas `nr`, `thema` en `volgorde` aan.
- **Situatie weghalen?** Verwijder het bestand.

## Schermafbeeldingen van bijlagen

De schermafbeeldingen (mails, chats) staan **bewust niet** in deze openbare repository: er staan namen en berichten van anderen op. Op de bijlagenpagina staat dan "niet openbaar".

Wil je een afbeelding toch tonen? Controleer eerst of er geen privégegevens van anderen op staan (of maak die onherkenbaar). Upload hem daarna in `assets/bijlagen/` met de naam uit `_data/bijlagen.yml` (bijv. `3.4-C-1.png`). Lokaal sluit `.gitignore` png's in die map uit. Pas die regel aan als je via git werkt.

## Markdown in het kort

```markdown
**vetgedrukt**, *schuin*
- opsommingsteken
[linktekst](https://voorbeeld.nl)
> citaat, bijvoorbeeld feedback van je opdrachtgever
```

## Let op

Deze repository is **openbaar**. Vraag toestemming voordat je namen of berichten van anderen publiceert.
