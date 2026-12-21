# Wijzigingen

De versienummers volgen [CalVer](https://calver.org/) (Calendar Versioning), in de vorm `jaar.maand.volgnummer`. `2026.12.0` is de eerste uitgave van december 2026; `2026.12.1` zou een verbetering daarop zijn.

Je gegevens uit een vorige versie worden vanzelf overgenomen, ook uit een oudere back-up.

## 2026.12.0 (21 december 2026)

De eerste versie met een nummer.

**Nieuw**

- Herhalen om de x dagen, en op een of meer uren per dag. Tot nu toe kon het alleen dagelijks, op het uur van de toevoeging zelf.
- **Evenwicht:** wordt er iets herhaald, dan toont de grafiek de periode tot het gemiddelde binnen 5% van zijn eindwaarde ligt, met het tijdstip en hoelang dat duurt. Het percentage kun je aanpassen, en de weergave uitzetten.
- Een vak **Herhaling** met alles wat herhaald wordt.

**Gewijzigd**

- Het gemiddelde gaat over één volledige herhaling, en minstens 24 uur. Bij een herhaling om de 3 dagen is dat dus het gemiddelde over 3 dagen, zodat de lijn niet mee op en neer gaat.
- Wat de weergave bepaalt, staat boven de grafiek, ook het aantal dagen prognose. De legende staat eronder.
- "Enkel de laatste herhaling telt" staat nu in het vak Herhaling.
- Op een smal scherm staan de instellingen en het importeren onder het logboek.

## Vóór 2026.12.0

De eerste publieke versie, van 15 december 2026, had nog geen nummer.
