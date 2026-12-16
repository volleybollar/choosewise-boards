# N15 Sökmotor och chattbot: design

> Beslutad med Johan 2026-12-16. Board-id N15 (Johans eget önskemål), fil `choosewise/boards/N15-sokmotor-chattbot.html`, engelskt namn **Search engine vs chatbot**.

## Varför

Johan ska göra en film till Skool som visar skillnaden mellan en sökmotor och en chattbot, och hur Google har slagit ihop dem. Boarden är bilden han pratar till. Den växer fram steg för steg så att tittaren förstår hur respektive tjänst fungerar, inte bara att de är olika. Filmen är inte inspelad än. Boarden byggs därför som en ny board i biblioteket och anpassas till rösten med synken efter inspelningen.

## Vad boarden gör

En lång board i fyra delar i samma bild. Ett webbläsarfönster står till höger, och delarna avlöser varandra i fönstret. Den vänstra kolumnen visar det som händer bakom fönstret. Rubriken byts för varje del. I del 3 glider delar ur del 1 och 2 ihop till en sida, så att tittaren ser att Google har slagit ihop dem. Sist kommer en summering där de tre delarna står sida vid sida.

Genomgående exempel: en elev söker **"why do leaves change color in fall"**. Samma fråga används i alla delarna. Eleven syns inte, bara skärmen och muspekaren.

### Del 1: How a search engine works

```
 How a search engine works
 ┌─ Index ──────┐   ┌──────────────────────────────────┐
 │ ▭ ▭ ▭ ▭      │   │ ⌕ why do leaves change color in… │
 │ ▭ ▭ ▭ ▭      │   ├──────────────────────────────────┤
 │ ▭ ▭ ▭ ▭      │   │ 1 Why leaves change color   ◀ ↖  │
 │              │   │ 2 Fall colors explained          │
 │ Built before │   │ 3 Leaf pigments for students     │
 │ you search   │   └──────────────────────────────────┘
 └──────────────┘     Finds pages that already exist
                                                    [kamera]
```

1. **Webben:** många förenklade webbsidor (färgad rubrikrad och grå streck, ingen text) dyker upp över hela scenen. Etikett: "The web".
2. **Indexet:** sidorna krymper och sorteras in i ett kartotek i vänsterkolumnen. Etikett: "Index", "Built before you search". Det här händer innan någon söker.
3. **Sökningen:** fönstret kommer fram till höger, muspekaren klickar i sökrutan och frågan skrivs fram.
4. **Matchningen:** orden i frågan matchas mot indexet. De kort som passar lyser i koppar och de andra tonas ned. En rangordnad lista med tre träffar visas i fönstret.
5. **Klicket:** muspekaren klickar på en träff och sidan öppnas i fönstret.
6. **Budskapet** landar under fönstret: *"Finds pages that already exist."*

### Del 2: How a chatbot answers

```
 How a chatbot answers
 ┌ Training data ┐   ┌──────────────────────────────────┐
 │ ▤▤▤▤▤▤ (låst) │   │      why do leaves change color… │
 │ Learned up to │──▶│ Leaves have green chlorophyll.   │
 │ a cutoff date │   │ In fall, trees stop making it.   │
 └───────────────┘   │ Yellow and orange pigments show. │
 ┌ Web search ───┐   │ [Source] [Source]                │
 │ ▭ ▭ right now │──▶└──────────────────────────────────┘
 └───────────────┘     Writes a new answer, word by word
                                                    [kamera]
```

7. Fönstret töms och blir en chatt. Elevens fråga skrivs fram och skickas.
8. **Träningsdata:** ett stort, stängt arkiv i vänsterkolumnen lyser upp. Etikett: "Training data", "Learned up to a cutoff date" (inget årtal, eftersom det skiljer sig mellan chattbotar).
9. **Webbsökning:** några webbsidor hämtas just nu och flyger mot chatten. Etikett: "Web search, right now".
10. **Svaret** skrivs fram ord för ord. Under svaret dyker små källor upp, som länkar till sidorna.
11. **Budskapet** landar: *"Writes a new answer, word by word."*

### Del 3: Google today: both in one

```
 Google today: both in one
  Clicked a result        ┌──────────────────────────────────┐
                          │ ⌕ why do leaves change color in… │
  15%  no AI answer       │ ┌ AI-generated answer ──────────┐│
   8%  with AI answer     │ │ Leaves have green chlorophyll…││
                          │ │ [Source] [Source]             ││
   1%  clicked a link     │ └───────────────────────────────┘│
       in the AI answer   │ 1 Why leaves change color        │
                          │ 2 Fall colors explained          │
  Source: Pew Research    └──────────────────────────────────┘
  Center, 2025 (U.S.)       AI answer on top, links below
                                                    [kamera]
```

12. Ordet **Google** står i rubriken, men det finns ingen logga och inga Google-färger. Svaret från del 2 krymper och lägger sig överst i fönstret, med etiketten "AI-generated answer" (generisk, inte Googles produktnamn). Träfflistan från del 1 glider in under svaret. Tunna linjer går från källorna i svaret ner till träffarna de bygger på.
13. **Budskapet** landar: *"AI answer on top, links below."*
14. **Klicken** i vänsterkolumnen, under "Clicked a result": först 15 % (no AI answer) och sedan 8 % (with AI answer), i koppar. Här ligger boardens enda ljud, ett klick.
15. Sedan 1 % "clicked a link in the AI answer" och källraden.

**Källan** är Pew Research Center, *Google users are less likely to click on links when an AI summary appears in the results* (Chapekis och Lieb, 22 juli 2025). Studien följde 900 vuxna i USA och deras Google-sökningar under mars 2025. När ett AI-svar visades klickade de på en vanlig träff vid 8 % av besöken, mot 15 % när inget AI-svar visades. Länkarna i själva AI-svaret klickades vid 1 % av besöken. https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/

### Del 4: summering

```
 Search engine vs chatbot
  Search engine      Chatbot            Google today
  ┌────────────┐     ┌────────────┐     ┌────────────┐
  │  (former)  │     │  (former)  │     │  (former)  │
  └────────────┘     └────────────┘     └────────────┘
  Finds pages that   Writes a new       AI answer on top,
  already exist      answer each time   links below
  You pick what      Training data      Fewer clicks:
  to click           plus web search    15% → 8%
                                                    [kamera]
```

16–18. Fönstret och vänsterkolumnen tonas bort. De tre kolumnerna byggs upp en i taget från vänster: rubrik, en förenklad miniatyr utan text, och två korta punkter. Kolumnen som kommer in har rubriken i koppar. När nästa kolumn kommer går den föregående tillbaka till vanlig färg. Den tonas inte ned, eftersom summeringen ska gå att läsa i sin helhet.

19. Vila i 2 sekunder med alla tre kolumnerna i full styrka och inget i koppar.

## Mål

- En board som visar hur en sökmotor och en chattbot fungerar, och hur Google har slagit ihop dem.
- Varje numrerat moment ovan är ett eget steg i tidslinjen, så att synken kan följa Johans röst.
- Riktiga siffror med källa i del 3, inga påhittade.

## Inte med

- Ingen tecknad elev, bara skärmen och muspekaren.
- Ingen riktig logotyp, inga Google-färger och inga riktiga webbadresser. Träffarnas rubriker är påhittade exempel.
- Siffran om avslutade sessioner (26 % mot 16 %) och SEO-företagens siffror från 2026 är inte med. De mäter annat eller kommer från kommersiella aktörer.
- Ingen filmmapp än. Den skapas när filmen är inspelad och boarden ska synkas.

## Det får inte bli

- Text under 42 px någonstans, inte heller i miniatyrerna (där ritas former, ingen text).
- Något i Borumi-rutan (x ≥ 1570 och y ≥ 720). Fönstret slutar vid x 1550 och summeringens kolumner vid x 1570.
- Påhittade fakta. Svaret om löven är allmänt känd biologi (klorofyll bryts ned, gula och orange färgämnen syns).
- Mer än en sak i koppar åt gången.

## Sätt att bygga (valt: A)

- **A. Ett fönster där delarna avlöser varandra (valt).** Keynote-känsla, stor text, och del 3 byggs bokstavligen av del 1 och 2.
- **B. Kameran åker längs en bred yta som i N1.** Överblick på slutet, men texten blir för liten i överblicken och åkningen har ingen pedagogisk poäng.
- **C. Delad skärm.** Jämförelsen syns hela tiden, men det blir för trångt med 42 px på halva bredden, och Borumi-rutan tar en del av den högra halvan.

Johan valde A och lade till summeringen sida vid sida på slutet.

## Johans beslut

- Till en film för Skool. En lång board, inte tre.
- Det är en elev som söker. Bara skärmen och muspekaren syns.
- Del 1 visar att indexet byggs innan sökningen görs.
- Del 2 visar att träningsdatan har ett slutdatum, och att svaret visar källor.
- Del 3: ordet Google i rubriken, ingen logga, inga Google-färger.
- Del 3 visar vad AI-svaret gör med klicken, med en riktig källa.
- Summering på slutet, med de tre delarna sida vid sida och de viktigaste skillnaderna i text under.

## Mina förslag, som Johan kan rätta

- Exempelfrågan "why do leaves change color in fall" (Johan valde en elev men ingen fråga).
- Texterna på boarden: rubrikerna för de fyra delarna, de tre budskapen och summeringens sex punkter (se skisserna).
- Källraden blir kort på boarden: "Source: Pew Research Center, 2025 (U.S.)". Hela källan står i den här designen och hör hemma i filmens beskrivning.
- **Ett enda klickljud**, när 8 % landar. Muspekarens klick är tysta. Tidigare sade jag ett klick per del, men reglerna tillåter högst ett per board.
- Längd ungefär 55 sekunder med provtider. Synken flyttar tiderna efter rösten.
- Kopparfärgen följer reglerna: en sak åt gången, och det som inte är i fokus tonas ned till 0,38. Undantaget är summeringen, där tidigare kolumner går tillbaka till full styrka.

## Kvar till byggaren

- Exakta mått och placeringar inom ramarna ovan, och hur kartoteket och arkivet ritas.
- Tiderna inom varje steg, i tempot "Lugn" (0,8 s in, 0,18 s mellan element).

## Klart när

- `stillbilder.py` ger inga fel och inga krockar med Borumi-rutan, och `ramkoll.py` svarar `ren`.
- Stillbilderna från varje del och från summeringen är granskade.
- En rad finns i `katalog.md` och i `docs/urval.md`, galleriet och översiktsbilden är ombyggda, och boarden har en miniatyr.
- Johan har sett boarden i webbläsaren och godkänt den innan något committas.

## Ändringar under bygget

- **Källorna i del 3** kopplas med numrerade ringar (1 och 2) i AI-svaret och på träffarna, i stället för tunna linjer. Linjerna korsade text i det 830 px breda fönstret.
- **Svaret i AI-rutan** krymper inte. Det behåller 42 px och visar de två första raderna, eftersom mindre text bryter mot regeln om minst 42 px.
- **Del 2:** kopior av de hämtade sidorna flyger längs pilen in mot chatten.
- **Etiketten "AI-generated answer"** och källorna kommer först när svaret har landat i rutan, så att ingen text glider över annan text.
- **Längd:** 55 sekunder med provtider, 42 steg för synken.
