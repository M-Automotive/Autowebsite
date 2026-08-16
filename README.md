# M-Automotive

Statische website, zonder supabase voor M-Automotive (Papendrecht). Geen build-stap, geen
dependencies: de bestanden in deze repo worden precies zo geserveerd.

## Structuur

    index.html          startpagina
    privacy.html        privacyverklaring
    vercel.json         security-headers en caching
    assets/fonts/       lokaal gehoste woff2-lettertypen
    assets/img/         foto's en logo's

## Lokaal bekijken

    python3 -m http.server 8000

Daarna http://localhost:8000 openen. Open de HTML niet via dubbelklik
(`file://`), want dan laden de lettertypen niet.

## Deploy

Vercel bouwt automatisch bij elke push naar `main`.
Framework preset: Other. Build command: leeg. Output directory: leeg.

## Bestandsnamen

Vercel draait op Linux en is hoofdletter- en tekengevoelig. `emblemnav.png`
en `emblem-nav.png` zijn daar twee verschillende bestanden, ook al maakt
Windows daar lokaal geen punt van. Hernoem een bestand dus nooit zonder de
verwijzing in de HTML mee aan te passen.
