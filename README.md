# Portfolio: Resultaatgericht handelen

Een eenvoudige website waarmee je met STARR-situaties laat zien hoe je resultaatgericht handelt.
De site draait op **GitHub Pages**. Je past alles aan in gewone tekstbestanden (Markdown), rechtstreeks op github.com. Je hoeft niets te installeren.

## Zo maak je hem van jezelf

1. **Fork of kopieer deze repository** naar je eigen GitHub-account
   (knop *Fork* rechtsboven, of *Use this template* als die er staat).
2. Ga in jouw repository naar **Settings → Pages**, kies bij *Source*: **Deploy from a branch**, branch **main**, map **/ (root)**, en klik *Save*.
3. Na een minuut of twee staat je site op `https://<jouw-gebruikersnaam>.github.io/<naam-van-de-repo>/`.

Elke wijziging die je opslaat (*Commit changes*) staat na ongeveer een minuut online.

## Welk bestand is wat?

| Bestand | Wat staat erin |
|---|---|
| `_config.yml` | Je naam, opleiding en de titel van de site |
| `index.md` | De homepage: introductie, opdracht en overzicht van de situaties |
| `_situaties/` | Eén bestand per STARR-situatie |
| `over-mij.md` | Korte introductie van jezelf en je leerdoel |
| `reflectie.md` | Je overkoepelende reflectie |
| `assets/bewijs/` | Hier zet je bewijsstukken (PDF's, foto's, screenshots) |
| `assets/css/style.css` | De opmaak. Bovenaan kun je de kleuren aanpassen |
| `_layouts/` | De sjablonen van de pagina's. Hier hoef je normaal niet aan te komen |

## Een situatie bewerken

Open een bestand in `_situaties/` en klik op het potloodje. Bovenaan staat een blok tussen `---` met gegevens:

```yaml
---
title: "Planning bijsturen na uitval van een groepslid"
volgorde: 1
samenvatting: "Eén zin over waar het over gaat."
periode: "februari – maart 2026"
context: "Projectgroep van 4 studenten"
indicatoren:
  - "Stelt concrete doelen"
  - "Stuurt bij als het nodig is"
---
```

Daaronder schrijf je de STARR-onderdelen. Laat de kopjes zo staan (`## Situatie`, `## Taak`, `## Actie`, `## Resultaat`, `## Reflectie`, `## Bewijs`), want dan krijgen ze automatisch hun gekleurde letter.

- **Nieuwe situatie toevoegen?** Kopieer een bestaand bestand in `_situaties/`, geef het een nieuwe naam (bijv. `04-mijn-nieuwe-situatie.md`) en verhoog `volgorde`.
- **Situatie weghalen?** Verwijder het bestand.

## Bewijs toevoegen

1. Ga naar de map `assets/bewijs/` → *Add file → Upload files*.
2. Link ernaar in je situatie:

```markdown
[Mijn planning (PDF)]({{ '/assets/bewijs/planning.pdf' | relative_url }})

![Foto van het eindresultaat]({{ '/assets/bewijs/eindresultaat.jpg' | relative_url }})
```

Gebruik bestandsnamen zonder spaties.

## Markdown in het kort

```markdown
**vetgedrukt**, *schuin*
- opsommingsteken
1. genummerde lijst
[linktekst](https://voorbeeld.nl)
> citaat, bijvoorbeeld feedback van je opdrachtgever
```

## Let op

Deze repository is **openbaar**. Zet er geen privégegevens van anderen in (namen, e-mailadressen, cijfers) zonder toestemming.
