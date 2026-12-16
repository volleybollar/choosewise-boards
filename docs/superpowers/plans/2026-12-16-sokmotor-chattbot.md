# N15 Sökmotor och chattbot: plan

> **För agenter:** följ planen steg för steg (superpowers:executing-plans). Stegen är kryssrutor (`- [ ]`).

**Mål:** en lång board, `choosewise/boards/N15-sokmotor-chattbot.html`, som i fyra delar visar hur en sökmotor fungerar, hur en chattbot svarar, hur Google har slagit ihop dem och vad det gör med klicken, och som sist har en summering sida vid sida.

**Arkitektur:** en HTML-fil med samma skelett som N5 och N14: `../tema.css`, en egen `<style>`, `<div class="cw ljus">`, GSAP och `../spelare.js`, och en tidslinje som slutar med `Tavla.start(tl)`. Vänsterkolumnen (x 120–560) visar det som händer bakom fönstret, och webbläsarfönstret står till höger (x 640–1550, y 230–850). Budskapen landar i ett band under fönstret (y 880–990). Delarna avlöser varandra med `autoAlpha`, som också sätter `visibility`. Då räknar varken kamerakollen eller ramkollen dolda delar.

**Teknik:** HTML, CSS och GSAP (`skills/board-sync/assets/gsap.min.js`), plus kontrollerna `stillbilder.py` och `ramkoll.py` (python3.12 och Playwright).

**Design:** `docs/superpowers/specs/2026-12-16-sokmotor-chattbot-design.md`

## Gemensamma krav

- Text minst 42 px överallt. Rubriken 84 px och tjocklek 300 vid x 120, y 96 (`.rubrik`), nyckeltal 96 px och tjocklek 200.
- Inget innehåll där x ≥ 1570 och y ≥ 720.
- Färger bara ur `tema.css`. Koppar på en sak åt gången, och det som inte är i fokus tonas ned till 0,38.
- All rörelse i en spolbar GSAP-tidslinje: inga CSS-animationer, ingen `setTimeout`, inga klassbyten.
- Tempot "Lugn": `power2.out`, 0,8 s in, 0,18 s mellan element i en följd.
- Ett enda ljud: `Tavla.ljud(tl, t, 'landa')` när 8 % landar.
- Engelska (amerikansk) på boarden, svenska kommentarer som förklarar varje avsnitt.
- Exakta texter på boarden:
  - Rubrikerna: "How a search engine works", "How a chatbot answers", "Google today: both in one", "Search engine vs chatbot".
  - Frågan: "why do leaves change color in fall".
  - Budskapen: "Finds pages that already exist", "Writes a new answer, word by word", "AI answer on top, links below".
  - Klicken: "Clicked a result", "15%" "no AI answer", "8%" "with AI answer", "1%" "clicked a link in the AI answer", "Source: Pew Research Center, 2025 (U.S.)".
  - Summeringen: "Search engine" ("Finds pages that already exist", "You pick what to click"), "Chatbot" ("Writes a new answer each time", "Training data plus web search"), "Google today" ("AI answer on top, links below", "Fewer clicks: 15% → 8%").

## Det som lättast går fel

- Två texter på samma plats när en del tonas ut och nästa in. Den gamla delen ska vara under 0,35 innan den nya passerar 0,35. Ramkollen fångar det.
- Text som skrivs fram och bryts till en ny rad som inte ryms i rutan. Bubblans och svarsrutans mått sätts för den färdiga texten.
- Element som ligger i Borumi-rutan medan de är osynliga. `autoAlpha` döljer dem, och fönstret slutar ändå vid x 1550.
- Seek vid export: framskrivningen sker i `onUpdate`, och synken spolar med `pause(t, false)`. Kontrollera med stillbilder mitt i skrivandet.
- Kopparfärgen ligger kvar på något efter att fokus har flyttats.

---

### Uppgift 1: boarden

**Filer:** skapa `choosewise/boards/N15-sokmotor-chattbot.html`

- [ ] **Steg 1: grenen.** Skapa grenen `n15-sokmotor-chattbot` från main i `~/Projekt/choosewise-boards`.
- [ ] **Steg 2: bygg boarden** enligt designens fyra delar och 19 moment, i den ordningen. Varje moment börjar minst 0,4 s efter förra momentets början, så att `synk.py --steg` ser det som ett eget steg.
- [ ] **Steg 3: starta servern** med `python3 -m http.server 8765` i repots rot, i bakgrunden.
- [ ] **Steg 4: stillbilder.** Kör `/opt/homebrew/bin/python3.12 -I choosewise/verktyg/stillbilder.py http://127.0.0.1:8765/choosewise/boards/N15-sokmotor-chattbot.html <scratch>/n15 <tider>`, med en tid mitt i varje moment och en i slutvilan. Det är godkänt när `fel []` visas och varje tid ger `ok`.
- [ ] **Steg 5: ramkoll.** Kör `/opt/homebrew/bin/python3.12 -I choosewise/verktyg/ramkoll.py http://127.0.0.1:8765/choosewise/boards/N15-sokmotor-chattbot.html`. Det är godkänt när den svarar `ren`.
- [ ] **Steg 6: titta på varje stillbild** med Read. Inget får vara under 42 px, det ska finnas luft runt allt, koppar på en sak åt gången, och texten ska stämma exakt med listan ovan. Rätta och kör om steg 4–6 tills allt är rent.

### Uppgift 2: galleri, katalog och översikt

**Filer:** skapa `choosewise/boards/miniatyrer/N15-sokmotor-chattbot.jpg` (640 × 360). Ändra `choosewise/boards/index.html` (gruppen "Johans egna", antalet 14 → 15), `choosewise/katalog.md` (en rad efter N14), `docs/urval.md` (en rad N15 efter N14) och `choosewise/oversikt.jpg` ("Choosewise boards · 168").

- [ ] **Steg 1: miniatyren.** Ta stillbilden från summeringens slutvila och gör om den till jpg: `sips -s format jpeg -z 360 640 <png> --out choosewise/boards/miniatyrer/N15-sokmotor-chattbot.jpg`.
- [ ] **Steg 2: galleriet.** Lägg ett kort efter N14 i samma mönster: `<a class="kort" href="N15-sokmotor-chattbot.html"><img src="miniatyrer/N15-sokmotor-chattbot.jpg" alt=""><span>N15 · Search engine vs chatbot</span></a>`.
- [ ] **Steg 3: katalogen.** Lägg in raden: `N15-sokmotor-chattbot.html` · **Search engine vs chatbot** · syfte · say it when: 'a search engine finds, a chatbot writes', 'it was trained on', 'Google does both now' · ljus · klick · byt: frågan, svaret och träffarna om filmen visar ett annat exempel.
- [ ] **Steg 4: översiktsbilden.** Bygg om den som för N14, med en tillfällig sida i scratchpad-mappen som renderas i 4702 px bredd. Jämför med den gamla bilden.
- [ ] **Steg 5: kontrollera** med `grep -o 'N15-sokmotor-chattbot[^"]*' choosewise/boards/index.html` att kortet finns, och att miniatyren finns på disken.

### Uppgift 3: Johan granskar, sedan commit och PR

- [ ] **Steg 1: öppna** boarden och galleriet i webbläsaren åt Johan. Mellanslag spelar om, och K visar Borumi-rutan.
- [ ] **Steg 2: vänta** på Johans godkännande. Rätta det han vill ändra och kör om kontrollerna i uppgift 1.
- [ ] **Steg 3: commit** på grenen med boarden, miniatyren, `index.html`, `katalog.md`, `docs/urval.md`, `oversikt.jpg`, designen och planen. Meddelandet slutar med `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- [ ] **Steg 4: PR** med `gh pr create --repo volleybollar/choosewise-boards`. Mergas först när Johan säger till.
