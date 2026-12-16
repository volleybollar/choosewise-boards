# N14 Enhetskarusell: plan för bygget

> **För agenter:** OBLIGATORISK UNDER-SKILL: använd superpowers:subagent-driven-development (rekommenderas) eller superpowers:executing-plans för att genomföra planen uppgift för uppgift. Stegen har kryssrutor (`- [ ]`).

**Mål:** en ny board, N14 Device carousel, där en enhet står still och en remsa bilder glider genom skärmen ett steg i taget, i fem varianter i en fil.

**Arkitektur:** en HTML-fil i `choosewise/boards/` med samma skelett som de andra boardsen. Överst i skriptet finns inställningen (`ENHET`, `BILDER`), sedan en tabell med måtten för de fem enheterna och sist en GSAP-tidslinje som spelaren (`spelare.js`) tar över. `?enhet=` i adressen går före `ENHET`, så att galleriet kan visa alla fem.

**Teknik:** HTML, CSS, GSAP (repots egen `skills/board-sync/assets/gsap.min.js`), kontrollverktygen i `choosewise/verktyg/` (Python 3.12 + Playwright).

**Design:** `docs/superpowers/specs/2026-12-16-enhetskarusell-design.md`. Läs den först. Måtten i dess tabell gäller exakt.

## Gemensamma krav

- Boarden är 1920 × 1080 px, ljus scen: `<div class="cw ljus">`.
- Inget innehåll där x ≥ 1570 och y ≥ 720 i något viloläge (Borumi-rutan). Det gäller också behållare: prickraden får inte vara 1920 px bred.
- Ingen text under 42 px. Bildtexten är 48 px.
- All rörelse i en GSAP-tidslinje (`gsap.timeline({ paused: true })`). Inga `@keyframes`, ingen `animation:`, ingen `setTimeout` och inga klass- eller textbyten i `tl.call`. Exporten spolar till enskilda bildrutor.
- Tempot är "Lugn": `power2.out` och 0,8 s.
- Tyst board: inget `Tavla.ljud`.
- Färger bara ur `tema.css`, med ett undantag som Johan har beslutat (2026-12-16): enhetens ram är `#0A0A0A` och silvret är `linear-gradient(180deg, #E9ECEF 0%, #C9CED4 55%, #AEB4BB 100%)`. Undantaget ska stå i en kommentar.
- Bilderna utanför skärmen har opaciteten 0,38 och bilden i skärmen 1.
- Engelska på boarden. Kommentarerna är på svenska och förklarar varje avsnitt, eftersom Johan är nybörjare och ska kunna ändra själv.
- Inga riktiga logotyper. Flödets appram är generiska former.
- Skelett som i `choosewise/prov/`: `<link rel="stylesheet" href="../tema.css">`, sist `<script src="../../skills/board-sync/assets/gsap.min.js">`, `<script src="../spelare.js">` och boardens skript som slutar med `Tavla.start(tl)`.
- Slutet är en vila: `tl.to({}, { duration: 2 })`.
- Ingen rubrik på boarden (då skulle bilderna till höger hamna i Borumi-rutan).
- **Inga commits förrän Johan har sett boarden i sin webbläsare och sagt ja** (Task 5). Arbeta på grenen `n14-enhetskarusell`.
- Lokal server under hela arbetet: `python3 -m http.server 8765` i repots rot. Kontrollerna körs med `/opt/homebrew/bin/python3.12 -I`.

## Granska särskilt

1. **En bild med annan form än skärmen**, till exempel en stående bild i laptopen: hela bilden syns, centrerad med skärmfärgen runt, utan beskärning eller sträckning. Testas i Task 2, steg 6.
2. **En lång bildtext** (cirka 60 tecken): den bryts till högst två rader inom bildtextens ruta och hamnar aldrig i Borumi-rutan. Testas i Task 2, steg 6.
3. **Bara några bilder har text:** bildtextraden visas (inte prickarna), och en bild utan text visar en tom rad. Prickarna visas bara när ingen bild har text. Testas i Task 2, steg 6.
4. **Okänt värde på enheten** (`?enhet=dator` eller ett stavfel i `ENHET`): boarden faller tillbaka på `laptop` utan JS-fel, i stället för att bli tom. Testas i Task 2, steg 5.
5. **Väldigt få eller många bilder** (1 och 12): 1 bild ger 1 steg utan fel. 12 bilder ger 12 steg och prickar som ryms och inte går in i Borumi-rutan. Testas i Task 2, steg 6.

---

### Task 1: Exempelbilderna

**Filer:**
- Skapa: `choosewise/boards/media/infografik-elev/` (6 jpg)
- Skapa: `choosewise/boards/media/visual-codes-stora/` (6 jpg)
- Skapa: `choosewise/boards/media/karusell/` (6 jpg)

**Gränssnitt:**
- Ger: filnamnen nedan, som uppgift 2 och 3 använder i `EXEMPEL`.

- [ ] **Steg 1: Förminska och kopiera med `sips`** (macOS), som jpg:
  - `infografik-elev/` (bredd 1440): ur `~/Projekt/AI-OS/media/grafik/infografik-stilar/` ta `inbyggda/scientific.png` → `0-scientific.jpg`, `elev/1-water-cycle-s86.png` → `1-water-cycle.jpg`, `elev/2-fractions-s69.png` → `2-fractions.jpg`, `elev/3-spanish-cafe-s17.png` → `3-spanish-cafe.jpg`, `elev/4-plate-tectonics-s133.png` → `4-plate-tectonics.jpg` och `elev/5-industrial-revolution-s85.png` → `5-industrial-revolution.jpg`.
  - `visual-codes-stora/` (behåll 1168 px): ur `~/Projekt/AI-OS/brands/choosewise/grafik/exempel/` ta `vc-hus-thermalview.jpg`, `vc-ko-skeletonview.webp`, `vc-klocka-mechanism.webp`, `vc-borg-timeline.webp`, `vc-vulkan-crosssection.webp` och `vc-termos-hiddenparts.jpg`, sparade som `hus-thermalview.jpg`, `ko-skeletonview.jpg`, `klocka-mechanism.jpg`, `borg-timeline.jpg`, `vulkan-crosssection.jpg` och `termos-hiddenparts.jpg`.
  - `karusell/` (bredd 680): `~/Projekt/AI-OS/media/social/mallar/kodlistan/bilder/01.png` till `06.png` → `kodlistan-01.jpg` till `kodlistan-06.jpg`.
  - Kommando per fil: `sips -s format jpeg -s formatOptions 85 -Z <bredd> <in> --out <ut>`.

- [ ] **Steg 2: Kontrollera**

Kör: `for d in infografik-elev visual-codes-stora karusell; do sips -g pixelWidth -g pixelHeight choosewise/boards/media/$d/*.jpg; done` och titta på listan.
Förväntat: 18 nya filer. Infografikerna är 1440 × ca 804, Visual codes ca 1168 × 880 och karusellsidorna 680 × 850.

- [ ] **Steg 3: Titta på tre av bilderna med Read** (en ur varje mapp): rätt bild och inte suddig.

### Task 2: Boarden med laptopen, och allt som är gemensamt

**Filer:**
- Skapa: `choosewise/boards/N14-enhetskarusell.html`
- Tillfällig: `choosewise/boards/_prov-N14.html` (tas bort i steg 7)

**Gränssnitt:**
- Använder: mapparna från uppgift 1.
- Ger (överst i skriptet, i den här ordningen):
  - `var ENHET = 'laptop';` med giltiga värden `datorskarm | laptop | surfplatta | telefon | telefon-flode`.
  - `var BILDER = null;` som är Johans egen lista `[{ fil: 'media/…', text: '…' }, …]`. `null` betyder enhetens exempelbilder.
  - `var EXEMPEL = { datorskarm: [...], laptop: [...], surfplatta: [...], telefon: [...], 'telefon-flode': [...] }`. Infografikerna gäller datorskarm och laptop, visual-codes-stora surfplatta, och karusell båda telefonerna. Alla `text: ''` utom laptopen, som får korta bildtexter (`'Scientific'`, `'Ages 8–9 · Science'`, `'Ages 11–12 · Maths'`, `'Ages 14–15 · Spanish'`, `'Ages 15–16 · Geography'`, `'Ages 13–14 · History'`, samma pillertexter som i filmen) så att galleriet visar båda lägena.
  - `var ENHETER = { <namn>: { skarm: { x, y, b, h }, ram, horn, bakgrund, plats: { b, h }, textY, delar } }`. `ram` är ramens tjocklek i px, `horn` en CSS-radie, `bakgrund` skärmens färg (`'#000000'`, eller `'#FFFFFF'` för telefon-flode), `plats` bildens plats i remsan, `textY` överkanten för bildtext och prickar, och `delar(cw)` en funktion som ritar det som är unikt för enheten (silver och appram). Uppgift 3 fyller i de fyra andra med måtten ur designens tabell.

- [ ] **Steg 1: Kör kontrollen innan filen finns**

Kör: `/opt/homebrew/bin/python3.12 -I choosewise/verktyg/ramkoll.py http://127.0.0.1:8765/choosewise/boards/N14-enhetskarusell.html`
Förväntat: fel (sidan saknas). Det visar att kontrollen faktiskt läser filen.

- [ ] **Steg 2: Bygg filen**

Delar, i den här ordningen i filen, var och en med en kommentar på svenska:
- **Inställningen** (`ENHET`, `BILDER`, `EXEMPEL`) och hur Johan byter till egna bilder. Läs `?enhet=` och falla tillbaka på `'laptop'` om värdet inte finns i `ENHETER` (Granska 4).
- **`ENHETER`** med bara `laptop` ifylld i den här uppgiften: skärm 520, 160, 880 × 492, ram 22, hörn `'28px 28px 6px 6px'`, plats 880 × 492, textY ca 790, och `delar` ritar silverunderdelen (1120 × 30 vid x 400 direkt under ramen, rundad nedtill) och urgröpningen (160 × 10, mitt på, `#A9B0B8`).
- **Lagren**, nerifrån och upp: skärmens bakgrund (en ruta i skärmens storlek), remsan (en `<img>` per bild, `width`/`height` = `plats`, `object-fit: contain` så att bilden aldrig beskärs, Granska 1), ramen (en `div` med tjock svart `border` runt ett genomskinligt hål och skugga), enhetens delar och sist bildtextraden eller prickarna.
- **Bildtexten:** en `div` per bild, alla på samma plats (centrerade, 1200 px breda vid x 360, 48 px, `--cw-text-ljus`, högst två rader) och alla med opacitet 0 från början. Bildtextraden visas om någon bild har text, annars prickarna (Granska 3).
- **Prickarna:** 16 px, mellanrum 22 px, `--cw-kant-ljus`, behållaren bara så bred som prickarna och centrerad på x 960.
- **Tidslinjen:** remsans plats `i` ligger på `skarm.x + (skarm.b − plats.b)/2 + i·(plats.b + 64)` minus förflyttningen. Remsan är centrerad i höjdled i skärmen. Före steg 1 står plats 0 där högergrannen står, så att skärmen är tom och bilderna väntar till höger (struktur först). Steg `n` (1…N) börjar vid `0,6 + (n − 1)·2,5` s. Remsan flyttas ett steg (0,8 s). Bild `n−1` går till opacitet 1 och bild `n−2` till 0,38 samtidigt. Bildtext `n−2` tonas ut på 0,3 s och bildtext `n−1` in på 0,5 s med start 0,3 s in i steget, så att synken räknar dem till samma steg. Prickens färg tweenas till `--cw-glod` (förra tillbaka till `--cw-kant-ljus`). Sist kommer `tl.to({}, { duration: 2 })`.

- [ ] **Steg 3: Stegen**

Kör: `/opt/homebrew/bin/python3.12 -I choosewise/verktyg/synk.py --steg choosewise/boards/N14-enhetskarusell.html`
Förväntat: `steg 0` till `steg 5` (6 steg för 6 bilder) och längden ca 16 s.

- [ ] **Steg 4: Stillbilder och ramkoll**

Kör: `/opt/homebrew/bin/python3.12 -I choosewise/verktyg/stillbilder.py "http://127.0.0.1:8765/choosewise/boards/N14-enhetskarusell.html" <scratch>/n14-laptop 0.3,1.0,3.9,15.5`
Förväntat: `fel` tom och `ok` för varje tid.
Kör: `/opt/homebrew/bin/python3.12 -I choosewise/verktyg/ramkoll.py http://127.0.0.1:8765/choosewise/boards/N14-enhetskarusell.html`
Förväntat: `ren`.
Titta sedan på de fyra stillbilderna med Read. Vid 0,3 s är skärmen tom och bilderna väntar till höger. Vid 1,0 s glider bild 1 in. Vid 3,9 s är bild 2 skarp med bildtexten "Ages 8–9 · Science". I slutet är bild 6 skarp. Inget får vara under 42 px.

- [ ] **Steg 5: Okänd enhet (Granska 4)**

Kör stillbilder.py mot `…/N14-enhetskarusell.html?enhet=dator` vid 3.9.
Förväntat: `fel` tom, och stillbilden visar laptopen.

- [ ] **Steg 6: Gränsfallen i en tillfällig kopia (Granska 1, 2, 3, 5)**

Kopiera boarden till `choosewise/boards/_prov-N14.html` och sätt `BILDER` där, en gång per fall:
- (a) `[{ fil: 'media/karusell/kodlistan-01.jpg', text: 'A portrait image in a landscape screen' }, { fil: 'media/infografik-elev/1-water-cycle.jpg', text: '' }]`. Förväntat vid steg 1: hela den stående bilden centrerad med svart runt, inte beskuren. Vid steg 2 visas en tom bildtextrad och inga prickar.
- (b) en bild med texten `'Ages 15–16 · Geography · Plate tectonics seen from space'`. Förväntat: `ramkoll.py` svarar `ren` och texten har högst två rader.
- (c) en enda bild. Förväntat: `synk.py --steg` ger 1 steg och stillbilder.py ger tom `fel`.
- (d) tolv bilder (infografikerna två gånger, utan text). Förväntat: 12 steg, prickarna ryms, och stillbilder.py ger `ok` i slutet.

- [ ] **Steg 7: Ta bort `_prov-N14.html`.** `git status` ska bara visa N14-filen och mediemapparna som nya.

### Task 3: Datorskärmen, surfplattan och de två telefonerna

**Filer:**
- Ändra: `choosewise/boards/N14-enhetskarusell.html` (fyra poster i `ENHETER` och deras `delar`)

**Gränssnitt:**
- Använder: `ENHETER`-formen och `delar(cw)` från uppgift 2. Ändra inte tidslinjen.

- [ ] **Steg 1: Kör kontrollen för en enhet som inte finns än**

Kör stillbilder.py mot `…?enhet=surfplatta` vid 3.9.
Förväntat: laptopen (det reservval som byggdes i uppgift 2). Det visar att posten saknas.

- [ ] **Steg 2: Fyll i de fyra posterna med måtten ur designens tabell**
- `datorskarm`: ram 24, hörn `'30px'`. `delar` ritar silverhalsen 96 × 104 (x 912) direkt under ramen och silverfoten 340 × 26 (x 790, rundad) under halsen. Både hals och fot ligger bakom ramen.
- `surfplatta`: ram 30, hörn `'46px'`, inga delar.
- `telefon`: skärm 790, 102, 340 × 737, ram 16, hörn `'56px'`, plats 340 × 425 (4:5, centrerad i höjdled, så att grannbilderna slutar ovanför y 720), bakgrund `#000000`.
- `telefon-flode`: som `telefon` men med bakgrunden `#FFFFFF`. `delar` ritar appramen inne i skärmen: en rund profilbild (44 px, kant 3 px `--cw-text-ljus`) och två grå streck (`--cw-kant-ljus`, 10 px höga, 150 och 96 px breda) ovanför bilden, och under bilden hjärta, pratbubbla, pil och bokmärke som en SVG med 3 px linje följt av två grå streck (260 och 180 px). Inga märken.
- Justera `textY` så att det är lika mycket luft mellan enhetens nederkant och bildtexten i alla fem (i skissen låg telefonens bildtext för nära).

- [ ] **Steg 3: Stillbilder, ramkoll och titta**

Kör för varje enhet `e` i `datorskarm surfplatta telefon telefon-flode`: stillbilder.py mot `…?enhet=<e>` vid `0.3,3.9,15.5` till `<scratch>/n14-<e>`, och ramkoll.py mot samma adress.
Förväntat: `fel` tom, `ok` vid alla tider och `ren` för alla fyra.
Titta på alla tolv stillbilderna med Read: svart ram, silver där det ska vara, Borumi-rutan fri, telefonens appram bara i flöde-varianten och bilderna hela.

- [ ] **Steg 4: Kör laptopen igen** (stillbilder och ramkoll som i Task 2, steg 4). Den ska vara oförändrad.

### Task 4: Galleri, katalog och översikt

**Filer:**
- Skapa: `choosewise/boards/miniatyrer/N14-enhetskarusell-<enhet>.jpg` (5 st, 640 × 360)
- Ändra: `choosewise/boards/index.html` (gruppen "Johans egna")
- Ändra: `choosewise/katalog.md` (efter N13-raden)
- Ändra: `docs/urval.md` (efter N10-raden i tabellen över egna nya)
- Ändra: `choosewise/oversikt.jpg`

- [ ] **Steg 1: Miniatyrerna.** Kör stillbilder.py för varje enhet vid slutvilan (längd − 0,5 s) och gör om PNG:n till jpg i 640 × 360: `sips -s format jpeg -z 360 640 <in.png> --out choosewise/boards/miniatyrer/N14-enhetskarusell-<enhet>.jpg`.

- [ ] **Steg 2: Galleriet.** I `index.html` lägger du fem kort efter N13 i gruppen "Johans egna" och ändrar antalet från `13` till `14`. Korten följer samma mönster som de andra: `<a class="kort" href="N14-enhetskarusell.html?enhet=<enhet>"><img src="miniatyrer/N14-enhetskarusell-<enhet>.jpg" alt=""><span>N14 · Device carousel · <Monitor|Laptop|Tablet|Phone|Phone feed></span></a>`. Ändra inget annat. Raden "144 boards" stämmer redan inte (det finns 166), men den nämns i överlämningen och lämnas orörd.

- [ ] **Steg 3: Katalogen.** Lägg till en rad efter N13 i samma form som de andra raderna: `` `N14-enhetskarusell.html` · **Device carousel** · En enhet (datorskärm, laptop, surfplatta eller telefon, med `?enhet=` eller ENHET överst) står still och en remsa bilder glider genom skärmen ett steg i taget, med bildtext eller prickar. · say it when: 'let's look at a few of them', 'here's the next one', 'swipe through' · ljus · tyst · byt: ENHET och BILDER (fil + text) överst i skriptet ``

- [ ] **Steg 4: Urvalet.** Lägg till `| N14 | Enhetskarusell | En enhet står still och bilderna glider genom skärmen ett steg i taget. Fem varianter: datorskärm, laptop, surfplatta, telefon och telefon med flöde. Johans önskemål 2026-12-16. |` efter N10-raden.

- [ ] **Steg 5: Översiktsbilden.** Bygg om den i samma utseende som den nuvarande `oversikt.jpg`: rubriken "Choosewise boards · 167", grupprubrikerna i koppar med antal, tolv kolumner med miniatyrerna och etiketterna under, och grupperna och ordningen ur `index.html` (alla fem N14-miniatyrerna i "Johans egna"). Gör det med en tillfällig HTML-sida i scratchpad-mappen som renderas med Playwright i 4702 px bredd. Lägg inget skript i repot. Jämför den nya med den gamla med Read: samma stil, och N14 syns.

- [ ] **Steg 6: Kontrollera länkarna**

Kör: `grep -o 'N14-enhetskarusell[^"]*' choosewise/boards/index.html` och kontrollera att varje `miniatyrer/…jpg` finns på disken.
Förväntat: fem länkar och fem bilder.

### Task 5: Johan tittar, och sedan commit och PR

- [ ] **Steg 1: Öppna för Johan.** Kör `open "http://127.0.0.1:8765/choosewise/boards/index.html"` och `open "http://127.0.0.1:8765/choosewise/boards/N14-enhetskarusell.html?enhet=laptop"`. Säg att mellanslag spelar om och att K visar Borumi-rutan.
- [ ] **Steg 2: Vänta på Johans ja.** Rätta det han säger, kör om kontrollerna för de varianter som berörs och visa igen.
- [ ] **Steg 3: Commit på grenen `n14-enhetskarusell`** med boarden, de 18 exempelbilderna, de fem miniatyrerna, `index.html`, `katalog.md`, `docs/urval.md`, `oversikt.jpg` och den här planen. Commit-meddelandet slutar med `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- [ ] **Steg 4: Pusha grenen och öppna en PR** mot `main`. PR-texten slutar med `🤖 Generated with [Claude Code](https://claude.com/claude-code)`. Mergea inte. Det gör vi först när Johan säger till.
