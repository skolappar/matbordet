# Matbordet – näringsslag och kroppen

Se på maten och välj vilket näringsslag som finns mest av – kolhydrater, proteiner eller fetter – och lär dig vad var och ett gör i kroppen. Tre nivåer, frågorna läses upp, fel kostar inget.

![Matbordet – näringsslag och kroppen](public/kort.png)

**Spela:** https://matbordet.skolappar.org · **På Skolappar:** [skolappar.org/app/matbordet](https://www.skolappar.org/app/matbordet) · öppen källkod (MIT)

## Om appen

Matbordet tränar kemi åk 7–9: kolhydrater, proteiner och fetter och deras funktioner i människokroppen (Lgr22 KE.7-9.1.6).

Nivå 1 – maten: en matvara ritas upp (potatis, havregryn, kycklingbröst, torsk, smör) och eleven väljer vilket näringsslag som finns mest av.
Nivå 2 – funktionen: en roll beskrivs (snabb energi, byggmaterialet i muskler och hud, energiförrådet, mest energi per gram, sockerarter till hjärnan) och eleven väljer näringsslag.
Nivå 3 – situationen: en bild visar en situation (kyla, styrketräning, nött hud, tom kropp inför ett lopp, lagrad energi) och eleven väljer vad kroppen behöver just nu.

Fem uppgifter per nivå, femton per runda. Stjärna bara vid rätt på första försöket; första felet ger ett tips, andra felet visar rätt bricka med puls och en mening som förklarar varför. Ingen tid, inga liv, ingen inloggning och inga länkar ut.

Alla meningar är förinspelade (mp3) och står också skrivna, så appen fungerar med ljudet avstängt. Faktat om näringsinnehåll kommer från Livsmedelsverkets livsmedelsdatabas; kunskapskravet är citerat ordagrant ur Skolverket, Lgr22. Appen ritar allt i kod och laddar inga bilder eller typsnitt utifrån.

## Läroplanen

Matbordet följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Kolhydrater, proteiner och fetter samt deras funktioner i människokroppen. (KE.7-9.1.6)

## Om Skolappar

Matbordet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Matbordet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
