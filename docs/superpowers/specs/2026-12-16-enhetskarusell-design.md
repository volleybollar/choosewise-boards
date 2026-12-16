# N14 Enhetskarusell: design

> Beslutad med Johan 2026-12-16 i en skissomgång i webbläsaren. Board-id N14 (Johans eget önskemål), fil `choosewise/boards/N14-enhetskarusell.html`, engelskt namn **Device carousel**.

## Varför

Johan vill kunna visa en serie bilder i filmerna på ett sätt som väcker nyfikenhet: tittaren ser bilden som är i fokus och anar de som kommer. Förebilden var en Instagram-karusell där en telefon står still och korten ligger bredvid. Ett typiskt tillfälle är filmen om infografikstilarna, där flera infografiker visas efter varandra. Boarden ska gå att använda i vilken film som helst, med vilka bilder som helst.

## Vad boarden gör

En enhet står still mitt i bilden. Bilderna ligger på rad i en remsa som går genom enhetens skärm. För varje steg glider remsan ett steg åt vänster, så att nästa bild kommer in i skärmen. Bilden i skärmen är skarp och de andra är nedtonade. Under enheten står en bildtext som byts med bilden. Om bildtexten lämnas tom visas prickar som anger var i serien man är.

```
   ┌────────┐   ┏━━━━━━━━━━━━━━┓   ┌────────┐
   │ bild 1 │   ┃    bild 2    ┃   │ bild 3 │      ← nedtonade bredvid
   │ (0,38) │   ┃   (skarp)    ┃   │ (0,38) │
   └────────┘   ┗━━━━━━━━━━━━━━┛   └────────┘
                  ▔▔▔▔▔▔▔▔▔▔▔▔▔▔   (silverfot / underdel)
                Style 86 · Storybook map        ← bildtext, eller prickar
                                          [kamera]
```

## Mål

- Fem varianter i en fil: **datorskärm**, **laptop**, **surfplatta** (liggande), **telefon** (bildvisare) och **telefon-flöde** (flöde i en app).
- Varje bild är ett eget steg i tidslinjen, så att synken kan låta nästa bild glida in när Johan börjar prata om den.
- Det ska gå enkelt att byta bilder och bildtexter när boarden kopieras till en film.

## Inte med

- Ingen 3D-vinkel och ingen hand som sveper. Enheten står rakt framifrån och står still.
- Inga riktiga logotyper eller appar. Flödets appram är generiska former.
- Inga ljud. Boarden är tyst (inget klick, eftersom ingen siffra eller inget omdöme landar).
- Filmen om infografikstilarna ändras inte. Den är byggd i presentationsmotorn, och boarden är till för kommande filmer.

## Det får inte bli

- Grannbilder som tävlar med bilden i fokus.
- Suddiga bilder för att små filer har förstorats.
- Text under 42 px, eller något i Borumi-rutan (x ≥ 1570 och y ≥ 720).

## Sätt att bygga (valt: 1)

1. **En fil med en inställning överst** (valt). Raden `ENHET` och listan `BILDER` står överst i skriptet. Adressen kan ta `?enhet=` för galleriets fem miniatyrer, på samma sätt som N11 tar `?samling=`. En rättning görs på ett ställe. Nackdelen är att filen också har koden för de enheter som inte används.
2. Fem separata filer. Varje fil är kortare, men samma rörelse finns i fem kopior som lätt glider isär.
3. Fem små filer med ett delat skript. Det mönstret finns inte någon annanstans bland boardsen, och skriptet måste följa med vid kopiering till en film.

Johan valde 1.

## Johans beslut

- **Utseende B, platt enhet:** ramen runt skärmen är **svart** och datorns fot och laptopens underdel är **silverfärgade**. Det är ett medvetet undantag från regeln att bara använda färger ur `tema.css`, eftersom det är så riktiga enheter ser ut. Undantaget skrivs i boardens kommentarer så att ingen "rättar" det senare.
- **Laptopen:** samma svarta ram som datorskärmen, en silverfärgad underdel som är bredare än locket och en liten urgröpning mitt på för att öppna locket.
- **Telefonen finns i två varianter:** som bildvisare (svart skärm och bara bilden) och som flöde (vit skärm med en rund profilbild och grå streck ovanför bilden, och hjärta, pratbubbla, pil och bokmärke plus två grå streck under).
- **Bildtext** under enheten som byts med bilden. Den går att lämna tom, och då visas prickarna i stället.

## Mina förslag, som Johan har sett i skisserna

- **Bilden beskärs aldrig.** Den behåller sin form och centreras i skärmen. Har den samma form som skärmen fyller den hela skärmen, annars får den svart kant (vit i telefon-flöde).
- **Nedtoning 0,38** för bilderna utanför skärmen, som i alla boards.
- **Prickarna:** en prick per bild, grå (`--cw-kant-ljus`), och den aktuella i koppar. Kopparn är det enda som markerar fokus.
- **Ingen rubrik** på boarden. Rubrikplatsen behövs inte, och med en rubrik skulle bilderna till höger hamna i Borumi-rutan.

## Mått (board-pixlar, 1920 × 1080, ur skisserna)

| Enhet | Skärmens hål (x, y, b × h) | Ram | Bild i remsan | Övrigt | Bildtext/prickar, y |
|---|---|---|---|---|---|
| datorskärm | 480, 150, 960 × 536 | 24 px, hörn 30 | 960 × 536 | silverhals 96 × 104 under ramen, silverfot 340 × 26 (rundad) | ca 900 |
| laptop | 520, 160, 880 × 492 | 22 px, hörn 28 upptill och 6 nedtill | 880 × 492 | silverunderdel 1120 × 30 (x 400), rundad nedtill, urgröpning 160 × 10 mitt på | ca 800 |
| surfplatta | 576, 120, 768 × 576 | 30 px, hörn 46 | 768 × 576 | – | ca 790 |
| telefon, telefon-flöde | 790, 102, 340 × 737 | 16 px, hörn 56 | 340 × 425 (4:5), centrerad i höjdled | flödets appram inne i skärmen | ca 900 |

Avståndet mellan bilderna i remsan är 64 px. I alla fem varianterna slutar grannbilderna ovanför y 720, så Borumi-rutan hålls fri utan att remsan behöver tonas bort.

## Rörelsen

- **Struktur först:** när boarden öppnar finns enheten och de tomma platserna (prickarna eller bildtextens rad). Steg 1 är att remsan glider in från höger och lägger bild 1 i skärmen. Steg 2 till N är var sin ny bild. N bilder ger alltså N steg och ett ankare per bild.
- **Varje steg:** remsan glider ett steg (0,8 s, `power2.out`). Samtidigt tonas bilden som lämnar ned till 0,38 och den som kommer upp till 1. Bildtexten tonas ut (0,3 s) och den nya in (0,5 s). Prickens färg tweenas.
- Allt i en GSAP-tidslinje, inga CSS-animationer och inga klassbyten (exporten spolar).
- Provtider: ca 2,5 s mellan stegen och 2 s vila på slutet. Sex exempelbilder ger ungefär 17 s, inom ramen 8–20 s.

## Inställningen överst i skriptet

```js
var ENHET = 'laptop';   // datorskarm | laptop | surfplatta | telefon | telefon-flode
var BILDER = [
  { fil: 'media/infografik-elev/1-water-cycle-s86.jpg', text: '' },
  ...
];
```

`?enhet=` i adressen går före `ENHET`. Varje enhet har en egen exempellista med bilder i rätt form, så att galleriets fem miniatyrer visar något vettigt. I en film skriver Johan in sin egen lista och tar bort de andra.

## Exempelbilderna

Repot är publikt. Alla exempelbilder är Choosewises eget material, som redan är publicerat eller ska publiceras.

- **datorskärm och laptop:** de fem elevexemplen ur filmen om infografikstilarna (`AI-OS/media/grafik/infografik-stilar/elev/`, 2752 × 1536). De förminskas till 1440 px bredd som jpg i `boards/media/infografik-elev/`.
- **surfplatta:** Visual codes-bilderna i 1168 × 880 ur `AI-OS/brands/choosewise/grafik/exempel/` (4:3), sex stycken till `boards/media/visual-codes-stora/`. De små i `media/visual-codes/` (640 px) blir suddiga i 768 px.
- **telefon och telefon-flöde:** sidorna ur Kodlistan-karusellen (`AI-OS/media/social/mallar/kodlistan/bilder/`, 1080 × 1350), sex stycken som jpg i 680 px bredd i `boards/media/karusell/`.

## Galleri, katalog och kontroll

- **Galleriet** (`boards/index.html`) får fem kort: `N14-enhetskarusell.html?enhet=<enhet>` med miniatyrerna `miniatyrer/N14-enhetskarusell-<enhet>.jpg`. Översiktsbilden byggs om.
- **Katalogen** (`katalog.md`) får en rad med say it when ('let's look at a few of them', 'here's the next one', 'swipe through') och en notering om de fem värdena av `?enhet=`.
- **`docs/urval.md`** får en N14-rad.
- **Kontroll** enligt `OMBYGGNAD.md`: `stillbilder.py` och `ramkoll.py` för alla fem varianterna (adress med `?enhet=`). Stillbilderna läses med Read. Johan ser boarden innan något committas, som vanligt.

## Lämnas till den som bygger

- Exakt avstånd mellan enhetens nederkant och bildtexten (telefonens bildtext låg lite trångt i skissen), och prickarnas storlek.
- Hur flödets appram ritas (SVG eller div:ar), så länge den är generisk.
- Skuggan under enheten.
- Ordningen på exempelbilderna.
