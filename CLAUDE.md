# mapalasky – pravidlá pre Claude

Mapa spoločných spomienok pre Lauru. Popis pre ľudí, súbory a ovládanie je v `README.md`, tu iba to, čo z kódu nie je jasné.

- Supabase projekt `lonzi-weby` (starý účet) je spoločný s `fulka`: 1 GB súborov a ~5 GB prenosu mesačne pre oba weby spolu.
  Prehľad pre ďalšie weby: `supabase/PREHLAD-PRE-DALSIE-WEBY.md`.
- SQL spúšťa Lonzi sám v SQL Editore, ty pripravíš skript.
- Knižnice dávaj do `vendor/` s verziou v mene. Keď zmeníš súbor v `PRECACHE` v `sw.js`, zvýš `VERSION`.

## Rozhodnutia

- Videá sa nenahrávajú (2026-12-10 zamietnuté: zaberajú veľa zo spoločného 1 GB, video 1:30 aj po zmenšení na 720p má ~24 MB).
  Pri Live Photo (`IMG_x.HEIC` + `IMG_x.MOV`) sa berie iba fotka a video sa potichu preskočí. Samostatné video vypíše hlášku.
- HEIC: najprv sa skúsi dekódovanie priamo v prehliadači (Safari to vie), inak sa stiahne `vendor/heic-to-1.6.7.js` (libheif, ~3 MB, ~0,8 MB zbalené).
  Načíta sa až pri prvej HEIC fotke, aby nespomaľoval editor. Výsledok sa ukladá ako JPG (Lonzimu je formát jedno).

- Fotka na celú obrazovku (lightbox): pás predošlá | aktuálna | ďalšia, prst ťahá celý pás (2026-12-10, predtým sa fotka
  iba posunula a vymenila – Lonzimu sa to nepáčilo). Na mobile ťuk na ľavú/pravú tretinu = predošlá/ďalšia fotka,
  iba v lightboxe (stred = dvojťuk zoom), myš zóny nemá. V galérii v paneli spomienky to Lonzi nechce, ťuk tam iba zväčší fotku.

## Testovanie

- Lokálne: `python3 -m http.server <voľný port>` v tomto priečinku, editor na `/?edit`.
- Headless Chrome: `node ~/projects/fb/tools/shot.js <url> <šírka> <out.png> @krok.js` (pozri hlavičku toho súboru).
  HEIC bol testovaný „pretiahnutím“ súborov na `#drop` cez `DataTransfer` (2 HEIC + MOV z Live Photo → 2 fotky, žiadna hláška).
  Dátum a GPS z ozajstnej iPhone HEIC fotky ešte overené neboli (ukážkové súbory ich nemajú).

## Otvorené

- Overiť HEIC na skutočnom iPhone (Safari) aj v Chrome na PC so skutočnou fotkou s GPS.
