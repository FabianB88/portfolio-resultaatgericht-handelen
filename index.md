---
title: Resultaatgericht handelen
---

<section class="hero" markdown="1">

# Resultaatgericht handelen

<p class="lead">In dit portfolio laat ik aan de hand van een aantal situaties uit mijn opdracht zien hoe ik doelen stel, prioriteiten bepaal en zorg dat er daadwerkelijk resultaat komt.</p>

</section>

## Wat versta ik onder resultaatgericht handelen?

<!-- Schrijf hier in je eigen woorden wat resultaatgericht handelen voor jou betekent.
     Gebruik eventueel de omschrijving uit je opleiding. -->

Resultaatgericht handelen betekent voor mij dat ik vooraf helder heb wat ik wil bereiken, mijn acties daarop afstem en tussentijds controleer of ik nog op koers lig. Als dat niet zo is, stuur ik bij.

<div class="kader" markdown="1">

**Over de opdracht**
Beschrijf hier kort de opdracht: voor wie, wat was de vraag, en in welke periode heb je eraan gewerkt.

</div>

## Mijn situaties

Elke situatie is uitgewerkt volgens de STARR-methode: **S**ituatie, **T**aak, **A**ctie, **R**esultaat en **R**eflectie.

{% assign situaties = site.situaties | sort: "volgorde" %}
<ul class="kaarten">
{% for s in situaties %}
  <li>
    <a href="{{ s.url | relative_url }}">
      <span class="nr">Situatie {{ s.volgorde }}</span>
      <h3>{{ s.title }}</h3>
      <p>{{ s.samenvatting }}</p>
    </a>
  </li>
{% endfor %}
</ul>

## Overzicht: welke gedragsindicator zie je waar?

<table>
  <thead>
    <tr><th>Situatie</th><th>Gedragsindicatoren</th></tr>
  </thead>
  <tbody>
  {% for s in situaties %}
    <tr>
      <td><a href="{{ s.url | relative_url }}">{{ s.title }}</a></td>
      <td>{{ s.indicatoren | join: ", " }}</td>
    </tr>
  {% endfor %}
  </tbody>
</table>
