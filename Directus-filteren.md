Voor semester 3 heb ik 7 verschillende experimenten gekregen om het filteren en sorteren weer te oefenen. 

👉 Experiment 1: Een lijst van mensen gesorteerd op name, asc

`https://fdnd.directus.app/items/person?fields=name&filter[squads][squad_id][cohort][_eq]=2627`

- ik heb alle namen gekregen van de studenten/docenten van jaar 2026/2027 (**op alfabetische volgorde**)

<hr>

👉 Experiment 2: Een lijst van mensen die beginnen met de letter D

`https://fdnd.directus.app/items/person?*.*.*&filter[squads][squad_id][cohort][_eq]=2627&fields=name&filter[name][_istarts_with]=d`

- in 2026/2027 is het alleen Dorien die met letter D begint

<hr>

👉 Experiment 3: Een lijst met mensen die niet beginnen met de letter K

`https://fdnd.directus.app/items/person?*.*.*&filter[squads][squad_id][cohort][_eq]=2627&fields=name&filter[name][_nistarts_with]=k`

- Ik heb kunnen filteren om alle namen die niet beginnen met k

<hr>

👉 Experiment 4: Een lijst van mensen die geboren zijn voor 2000

`https://fdnd.directus.app/items/person?fields=name,birthdate&filter[year(birthdate)][_lt]=2000`

- ik heb kunnen filteren om het geboortejaar voor het jaar 2000. Met `[_lt]` heb ik kunnen filteren **VOOR** het jaar 2000

<hr>

👉 Experiment 5: Een lijst van mensen die geboren zijn tussen 2000 - 2008

<hr>

👉 Experiment 6: Haal een lijst van alle unieke fav_tag op, en laat zien hoeveel mensen die tag hebben

<hr>

👉 Experiment 7: Haal een lijst op van iedereen met de role "squad_leader"

<hr>




