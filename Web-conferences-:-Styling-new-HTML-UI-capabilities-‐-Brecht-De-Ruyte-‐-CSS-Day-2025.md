# Aantekeningen – CSS Day: Styling Select Elements & Open UI

Ik was opzoek naar een interessante conferences en ik kwam die van [Brecht De Ruyte tegen](https://youtu.be/SsBC0dx0xyM?si=Arj5jHWlBwKZSY1s). Brecht werkt voor [IO](https://www.iodigital.com/en/what-we-do) hij heeft uitleg gegeven over het stylen van UI capabilities. 

**Onderwerp**
* Hoe kunnen we HTML-formulieren (vooral `<select>`) beter stylen zonder JavaScript-libraries?
* Nieuwe CSS- en HTML-features maken dit mogelijk.
* Focus op toegankelijkheid (accessibility), prestaties en design.

**Probleem van vroeger**
* `<select>` elementen waren moeilijk te stylen.
* Daarom gebruikten ontwikkelaars vaak JavaScript-libraries.
* Nadelen van libraries:

  * Extra code → slechtere prestaties.
  * Moeilijk te overschrijven met CSS.
  * Accessibility werkt niet altijd goed.

**Belangrijke quote:**
> Styling van UI hoort thuis in CSS, niet in JavaScript.


## Open UI
**Wat is Open UI?**

* Een W3C-communitygroep.
* Doel: Ingebouwde HTML-elementen beter stijlbaar maken.
* Nieuwe standaarden ontwikkelen voor webcomponenten.

Missie:
> Webontwikkelaars moeten standaard UI-elementen kunnen stylen en uitbreiden.


## Nieuwe mogelijkheden uit Open UI
1. Popover API
* Popups maken met alleen HTML + CSS.
* Vaak geen JavaScript meer nodig.
* Werkt in moderne browsers.

2. Invokers
* Dialogen openen met HTML.
* Minder JavaScript nodig.

3. Top Layer
* Speciale laag boven de pagina.
* Wordt gebruikt voor:
  * Popovers
  * Dialogs
  * Select dropdowns

Voordeel:
`Geen z-index: 9999999 meer nodig.`

## Customizable Select

**Oude situatie**
* Select-elementen konden nauwelijks gestyled worden.

**Nieuwe situatie**
Met:
`appearance: base-select;`


kun je een select-element aanpassen terwijl:
* toegankelijkheid behouden blijft;
* toetsenbordnavigatie blijft werken;
* schermlezers blijven werken.

## Wat kun je stylen?
Nieuwe onderdelen:

**Picker Icon**
* Het pijltje van de dropdown.

_Voorbeeld:_
* Pijltje laten draaien wanneer dropdown opent.

**Picker Select**
* Het dropdownvenster zelf.
* `borders`, `padding`, kleuren aanpassen.

_Options:_
* Hover states.
* Focus states.
* Eigen kleuren.

Accessibility (heel belangrijk)
Brecht benadrukt steeds:
- Gebruik labels bij formuliervelden.

- Toetsenbordnavigatie moet blijven werken.

- Screenreaders moeten blijven werken.

Niet alles wat er mooi uitziet is automatisch toegankelijk.


**Belangrijkste boodschap**

1. Minder afhankelijk worden van JavaScript-libraries.
1. Meer mogelijkheden rechtstreeks in HTML en CSS.
1. Accessibility mag nooit vergeten worden.
1. Experimenteer en maak leuke dingen.
1. Het web moet niet alleen functioneel zijn, maar ook leuk om mee te werken.

**Conclusie**
Open UI ontwikkelt nieuwe standaarden waarmee standaard HTML-componenten zoals `<select>` volledig gestyled kunnen worden met CSS, zonder toegankelijkheid te verliezen. Dankzij nieuwe features zoals `appearance: base-select`, `Popover API`, `Top Layer`, `Anchoring` en `Transition Behavior` kunnen ontwikkelaars moderne, interactieve en toegankelijke interfaces bouwen met veel minder JavaScript.

