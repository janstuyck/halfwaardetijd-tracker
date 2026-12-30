# Handleiding: Halfwaardetijd tracker

**[Open de tracker](https://janstuyck.github.io/halfwaardetijd-tracker/)**

De tracker toont een niveau in functie van de tijd. Elke toevoeging doet het niveau stijgen, en intussen daalt het voortdurend: na één halfwaardetijd, ook halveringstijd genoemd, blijft de helft over, na twee een kwart, enzovoort.

- [Snel beginnen](#snel-beginnen)
- [De grafiek](#de-grafiek)
- [Herhalen](#herhalen)
- [Instellingen](#instellingen)
- [Je gegevens bewaren](#je-gegevens-bewaren)
- [Voorbeelden](#voorbeelden)
- [Het rekenmodel](#het-rekenmodel)
- [Zelf gebruiken of aanpassen](#zelf-gebruiken-of-aanpassen)

## Snel beginnen

1. Vul bij **Instellingen** de halfwaardetijd in, en welke hoeveelheid je 100% noemt.
2. Vul bij **Toevoeging registreren** het tijdstip en de hoeveelheid in, en klik op **Toevoegen**.
3. Klik boven de grafiek op **Alles** om het volledige verloop te zien, ook de prognose.

Vergissing? In het **logboek** kun je elke toevoeging wijzigen of verwijderen. Een toevoeging mag ook in de toekomst liggen.

## De grafiek

**Oranje is alles wat met herhalen te maken heeft**, ook de vinkjes en de waarden buiten de grafiek. Blauw is zonder herhaling.

| Lijn | Wat ze toont |
|---|---|
| Blauw, vol | het niveau tot nu |
| Blauw, gestreept | de prognose als er buiten het logboek niets meer bij komt |
| Oranje, gestreept | het niveau als de aangevinkte toevoegingen herhaald worden |
| Blauw en oranje, gestippeld | het gemiddelde niveau van de 24 uur ervoor, zonder en met herhaling |
| Oranje, dun en vol | de waarde waar het gemiddelde met herhaling naartoe gaat (de asymptoot) |
| Oranje, verticaal | het [evenwicht](#tot-het-evenwicht) |
| Rode driehoekjes | de toevoegingen uit het logboek |

De oranje lijn en de twee gemiddelden kun je boven de grafiek aan- en uitzetten. Daar kies je ook hoeveel dagen de grafiek vooruitkijkt (**Prognose**).

Bij een herhaling om de 2 of meer dagen gaan de gemiddelden over die hele periode in plaats van over 24 uur. Anders zouden ze mee op en neer gaan met elke toevoeging.

- **Zoomen:** met het muiswiel, of met de handvatten van de balk onder de grafiek.
- **Opschuiven:** sleep in de grafiek.
- **Waarden aflezen:** beweeg over de grafiek, of tik erop.

## Herhalen

Vink **Herhalen** aan bij een toevoeging in het logboek, of meteen bij het registreren. In het vak **Herhaling** kies je daarna om de hoeveel dagen, en op welke uren. De oranje lijnen tellen die toevoeging dan telkens nog eens bij. Er komt niets bij in het logboek zelf.

- **Meer keren per dag:** voeg uren toe met **+ Tijdstip**. De hoeveelheid is telkens dezelfde.
- **De toevoeging zelf neemt de plaats in van het dichtstbijzijnde uur.** Registreer je om 8.55 uur en herhaal je om 9 en 21 uur, dan volgt eerst 21 uur. Zo telt ze niet dubbel.
- **De herhalingen komen boven op het logboek.** Registreer je op die dagen ook zelf een toevoeging, dan telt oranje er twee. Wil je een prognose vanaf je huidige niveau, vink dan alleen je recentste toevoeging aan.
- **"Enkel de laatste herhaling telt"** laat een herhaling stoppen zodra een latere aangevinkte toevoeging begint. Voorbeeld: je herhaalt 0,5 elke dag om 9 uur, en vanaf de 15e 1 elke dag om 20 uur. Met de schakelaar aan komt er vanaf de 16e alleen nog 1 om 20 uur bij. Met de schakelaar uit lopen beide door.
- **Een andere hoeveelheid 's ochtends dan 's avonds?** Vink twee toevoegingen aan, en laat "Enkel de laatste herhaling telt" uit.

### Tot het evenwicht

Bij een herhaling gaat het gemiddelde niveau op de lange duur naar een vaste waarde, de asymptoot. Er verdwijnt dan evenveel als er bij komt. In het vak **Evenwicht** boven de grafiek lees je wanneer het gemiddelde daar binnen 5% van ligt, en hoelang dat duurt vanaf de start van de herhaling. Het percentage kun je zelf kiezen.

- De knop **Evenwicht** toont de periode van de start van de herhaling tot dat tijdstip. Hij is er enkel als **Toon op grafiek** aan staat.
- De knop **Alles** toont het volledige logboek. Staat **Toon op grafiek** aan, dan loopt hij tot het evenwicht en is hij oranje, anders loopt hij tot het einde van de prognose.
- Met **Toon op grafiek** tekent de grafiek de asymptoot en het evenwicht, en opent hij met die periode. Haal je het vinkje weg, dan verdwijnen beide lijnen en de knop, en opent hij met de laatste week.

## Instellingen

| Instelling | Betekenis |
|---|---|
| Halfwaardetijd (uur) | de halveringstijd: de tijd waarin het niveau halveert als er niets bij komt |
| Opnameduur (uur) | hoelang het duurt voor een toevoeging er volledig bij is; ze komt er gelijkmatig bij. Vul 0 in als dat ogenblikkelijk gaat |
| Hoeveelheid die 100% is | je referentie, bijvoorbeeld één standaardtoevoeging of een grenswaarde |

De hoeveelheid heeft geen vaste eenheid: milligram, becquerel, graden, … Gebruik wel overal dezelfde.

**Omrekenen naar een halfwaardetijd (halveringstijd) in uur**

| Je kent | Reken |
|---|---|
| een halfwaardetijd in dagen | × 24 |
| een halfwaardetijd in minuten | ÷ 60 |
| een tijdconstante τ in uur | × 0,693 |
| een ventilatievoud n (verversingen per uur) | 0,693 ÷ n |

## Je gegevens bewaren

Alles wat je invult, staat in het geheugen van je eigen browser. De pagina stuurt niets door: verbindingen naar andere servers zijn in de pagina zelf geblokkeerd. GitHub, dat de pagina aanbiedt, ziet wel dat je ze bezoekt, zoals elke website.

Na een update staat er bovenaan de pagina kort wat er veranderd is. Je hoeft daar niets voor te doen: open je de tracker via de link, dan heb je altijd de nieuwste versie. Wie de bestanden zelf gedownload heeft, krijgt geen melding.

Dat alles in je browser staat, heeft ook gevolgen:

- **Elk toestel en elke browser heeft zijn eigen gegevens.** Er is geen synchronisatie.
- **Wis je de browsergegevens, dan ben je alles kwijt.** Safari kan ze ook zelf wissen als je de pagina 7 dagen niet bezoekt. In een privévenster verdwijnen ze bij het sluiten.
- **Wie dezelfde browser gebruikt, kan je gegevens zien.** Op een gedeelde computer gebruik je achteraf **Alles wissen**.

Maak daarom geregeld een kopie:

- **Back-up bewaren** geeft een bestand met alle toevoegingen en instellingen. Met **Back-up terugzetten** laad je het opnieuw, ook op een ander toestel. Dat vervangt wat daar staat.
- **Exporteer en kopieer** geeft de toevoegingen als tekst, bijvoorbeeld voor een rekenblad. **Importeer regels** leest hetzelfde formaat: `dd/mm/jjjj uu:mm;hoeveelheid`, bij een herhaling met `;dagelijks` of `;elke 3 dagen` erachter, en eventueel de uren: `;dagelijks om 08:00, 20:00`. Regels die er al staan, worden overgeslagen.

## Voorbeelden

Het model past overal waar iets afneemt in verhouding tot hoeveel er nog is. De getallen hieronder zijn met de tracker zelf berekend.

### Stoffen in het lichaam

**Cafeïne.** De halfwaardetijd is bij de meeste volwassenen ongeveer 5 uur, maar verschilt sterk van persoon tot persoon.

| Halfwaardetijd | Opnameduur | 100% | Toevoegingen |
|---|---|---|---|
| 5 | 0,5 | 100 (mg) | 100 mg om 8.00, 10.30 en 15.00 uur |

Om 23 uur staat het niveau nog op 65%, dus zo'n 65 mg. Iets meer dan de helft daarvan komt van de kop van 15 uur.

### Radioactiviteit

Vul als opnameduur 0 in, tenzij de activiteit geleidelijk opgebouwd wordt.

**Verval van een bron.** Technetium-99m, veel gebruikt in ziekenhuizen, heeft een halfwaardetijd van 6,01 uur. Van een bron van 500 MBq is na 24 uur nog 6,3% over, en na 48 uur nog 0,4%.

**Opslag van afval.** Er komt elke dag 10 MBq jodium-131 bij (halfwaardetijd 8,02 dagen = 192,5 uur). Vink bij de toevoeging **Herhalen** aan, en je ziet de voorraad oplopen tot ze rond 116 MBq blijft schommelen. Na 35 dagen zit het gemiddelde daar binnen 5% van. Vanaf dan vervalt er per dag zo goed als evenveel als er bij komt.

**Activering.** Bij het bestralen van een materiaal ontstaat er gelijkmatig activiteit, terwijl een deel al vervalt. De opnameduur is dan de bestralingstijd, en de hoeveelheid is wat er in totaal gemaakt wordt. Voor fluor-18 (halfwaardetijd 1,83 uur) en 2 uur bestralen is op het einde nog 70% aanwezig. De rest is intussen vervallen.

### Meet- en regeltechniek

Een systeem van de eerste orde (PT1, laagdoorlaatfilter) heeft een tijdconstante τ. De halfwaardetijd is 0,693 × τ.

**RC-filter.** Een blokpuls met amplitude U en duur D op een RC-filter met τ = R × C:

| Veld | Invullen | Voorbeeld: 5 V gedurende 0,5 s, τ = 1 s |
|---|---|---|
| Halfwaardetijd | 0,693 × τ | 0,693 |
| Opnameduur | D | 0,5 |
| Hoeveelheid | U × D ÷ τ | 2,5 |
| 100% | U | 5 |

De tracker rekent in uren, dus lees hier 1 uur als 1 seconde. Op het einde van de puls staat de uitgang op 39,3% (1,97 V), precies wat de formule 1 − e^(−D/τ) geeft.

**Warmwaterbuffer.** Neem als niveau het aantal graden boven de omgeving. Een buffer met een halfwaardetijd van 30 uur wordt elke dag in 2 uur tijd 20 °C opgewarmd. Na enkele dagen schommelt hij tussen 28 en 46 °C boven de omgeving, met een gemiddelde van 36 °C. Zo zie je hoe een betere isolatie (een langere halfwaardetijd) het gemiddelde en de schommeling verandert.

**Alarm met uitdovende teller.** Elke storing telt voor 1, de halfwaardetijd is 1 uur, de opnameduur 0, en 100% is de alarmdrempel van 5. Vijf storingen binnen 20 minuten brengen de teller op 89%. Na nog een uur zonder storing is dat 45%. Losse storingen geven zo geen alarm, een reeks wel.

### Gebouwen en milieu

**CO₂ in een vergaderzaal.** Neem als niveau het aantal ppm boven de buitenlucht. Zes mensen samen ademen per uur ongeveer 120 liter CO₂ uit. In een zaal van 50 m³ is dat 2400 ppm per uur, dus 4800 ppm in een vergadering van 2 uur.

| Halfwaardetijd | Opnameduur | 100% | Hoeveelheid |
|---|---|---|---|
| 0,693 (1 verversing per uur) | 2 | 1000 (ppm) | 4800 |

Op het einde van de vergadering zit je 2075 ppm boven de buitenlucht, en 2 uur later nog 281 ppm. Met een dubbele ventilatie (halfwaardetijd 0,347) kun je meteen vergelijken.

**Afbraak in de bodem.** Voor bestrijdingsmiddelen wordt vaak de DT50 opgegeven: het aantal dagen waarin de helft afgebroken is. Vul DT50 × 24 in als halfwaardetijd en registreer elke behandeling. Je ziet dan of er bij de volgende nog een rest aanwezig is.

### Andere

**Trainingsbelasting.** In een veelgebruikt model uit de sport telt elke training mee voor de conditie, met een tijdconstante van 42 dagen, en voor de vermoeidheid, met een van 7 dagen. Dat zijn halfwaardetijden van ongeveer 699 en 116 uur.

**Effect van reclame.** In de marketing beschrijft men het naeffect van een campagne vaak met een halfwaardetijd ("adstock"), bijvoorbeeld 2 weken, dus 336 uur.

### Wanneer het model niet past

- **Alcohol.** Het lichaam breekt alcohol af met een vrijwel vaste hoeveelheid per uur, niet met een halfwaardetijd. De tracker geeft dan een verkeerd beeld.
- **Vervalreeksen**, waarbij het vervalproduct zelf ook radioactief is.
- **Een halfwaardetijd die verandert**, bijvoorbeeld omdat een proces verzadigd raakt of van de temperatuur afhangt.
- **Zeer snelle processen.** De grafiek rekent om de 10 minuten een punt uit. Kies voor een halfwaardetijd van minder dan ongeveer een half uur een andere tijdschaal, zoals bij het RC-filter.

## Het rekenmodel

Een toevoeging `a` komt er gelijkmatig bij over de opnameduur `D`. Intussen neemt alles af met `k = ln 2 / halfwaardetijd`. Met `u` het aantal uren sinds de toevoeging is haar bijdrage:

| | |
|---|---|
| u ≤ 0 | 0 |
| 0 < u ≤ D | a/D · (1 − e^(−k·u)) / k |
| u > D | a/D · (1 − e^(−k·D)) / k · e^(−k·(u − D)) |

Het niveau is de som van alle bijdragen, gedeeld door de hoeveelheid die 100% is.

**Ter controle:** één toevoeging van 1, met een halfwaardetijd van 24 uur, een opnameduur van 1 uur en 100% = 1, geeft 98,57% na 1 uur, 95,76% na 2 uur en 49,28% na 25 uur.

**Het 24-uursgemiddelde** is exact berekend. Wat er in 24 uur verdwijnt, is k × 24 × het gemiddelde niveau, en dat is ook wat er bij kwam min wat het niveau gestegen is:

`gemiddelde = (toegevoegd in 24 uur − stijging in 24 uur) / (24 · k)`

Voor een langere periode geldt hetzelfde, met het aantal uren van die periode in plaats van 24.

**Het evenwicht.** Op de lange duur verdwijnt er evenveel als er bij komt, dus:

`asymptoot = hoeveelheid × keren per dag / (24 · dagen tussen twee herhalingen · k)`

Zijn alle losse toevoegingen opgenomen, dan halveert de afstand tot de asymptoot elke halfwaardetijd. Van 5% naar 2,5% duurt dus één halfwaardetijd langer.

**Vuistregels**
- Voeg je elke dag dezelfde hoeveelheid toe, dan schommelt het niveau uiteindelijk rond `hoeveelheid per dag × halfwaardetijd / 16,6`.
- Dat evenwicht is na vijf halfwaardetijden voor 97% bereikt.

## Zelf gebruiken of aanpassen

De tracker is één HTML-bestand met een grafiekbibliotheek en een lettertype erbij. Download de repository (**Code → Download ZIP**), pak ze uit en open `index.html`. Dat werkt ook zonder internet.

De code staat onder de [MIT-licentie](LICENSE): je mag ze vrij gebruiken, aanpassen en verspreiden, als je de licentietekst erbij laat. Meegeleverd zijn:

| Onderdeel | Licentie |
|---|---|
| [Apache ECharts](https://echarts.apache.org/) 5.5.0 | [Apache 2.0](vendor/echarts-LICENSE.txt) |
| Lettertype [Literata](https://github.com/googlefonts/literata) | [SIL Open Font License 1.1](fonts/OFL.txt) |
