# Mijn Krachttraining – Android PWA

## Inhoud
- `index.html`: de app
- `manifest.webmanifest`: installatiegegevens
- `sw.js`: offline cache

## Belangrijk: installatie
Een PWA moet via **HTTPS** of localhost worden aangeboden. Een bestand rechtstreeks openen (`file://`) ondersteunt installatie en service workers niet.

Gratis publicatie-opties:
1. Maak een gratis repository op GitHub en upload deze drie bestanden.
2. Schakel GitHub Pages in via Settings → Pages → Deploy from a branch → main / root.
3. Open de door GitHub Pages gegeven HTTPS-link op je Android-telefoon in Chrome.
4. Kies ⋮ → App installeren of Toevoegen aan startscherm.

## Gebruik
- Start Workout A of B.
- Een open training kan via het overzicht worden hervat met 'Verder met mijn training'.
- Afgeronde trainingen kunnen achteraf worden bewerkt; de oorspronkelijke trainingsdatum blijft behouden.
- Na het afvinken van een set start de rusttimer automatisch direct onder de betreffende oefening.
- Elke oefening toont een kleine schematische lijnillustratie.
- Per set kun je gewicht en herhalingen aanpassen met +/− of via het invoerveld.
- De laatste afgeronde uitvoering van dezelfde workout wordt als referentie getoond.
- Sets worden direct lokaal opgeslagen.
- De timer telt af op basis van een eindtijd; na terugkeer in de app wordt de resterende tijd opnieuw berekend.
- Geschiedenis, grafieken, records en JSON/CSV-export zijn beschikbaar via de navigatie.

## Gegevens en privacy
Trainingsgegevens staan in de lokale opslag van de browser op dit apparaat. Wis browsergegevens niet zonder eerst een JSON-back-up te maken. Deze eerste versie synchroniseert niet tussen apparaten.

## Technische grenzen
- Offline gebruik werkt nadat de app eenmaal online is geopend en de service worker is geïnstalleerd.
- Een browser kan timer-intervals pauzeren wanneer de app op de achtergrond staat. De eindtijdbenadering corrigeert de resterende tijd bij terugkeer; een gegarandeerde achtergrondalarmservice is niet mogelijk met alleen een eenvoudige PWA.
- Browsernotificaties vereisen toestemming en kunnen per Android-versie/batterij-instelling verschillen.
- Dit pakket is niet als native APK gebouwd.


## Bijwerken
Vervang bij een nieuwe versie de bestaande bestanden in GitHub. Wis geen browsergegevens en gebruik de JSON-back-up voordat je wijzigingen aan de opslag uitvoert.
