# Lumo – Aventura Săritoare

Platformer 2D pentru mobil, în stil clasic de aventură cu sărituri. Personaj, nivele și grafică originale,
desenate integral din cod (Canvas), fără asset-uri externe. HTML5 + JavaScript vanilla, fără build.

**Joacă aici:** https://andrei0182.github.io/Mario/

## Cum se joacă

Ghidează-l pe **Lumo** prin **30 de nivele** în cinci lumi: pajiști, peșteri de cristal, cetăți din nori,
ghețari alunecoși și văi de lavă. Nivelul 20 (*Castelul lui Ghimpor*) e doar lupta cu șeful: **Ghimpor**,
o creatură cu carapace roșie plină de țepi, care stă în vârful unui turn mecanic (stâlp pe o roată dințată,
cu două brațe care se leagănă ca un balansoar). Urcă pe platformele brațelor până la el, ferește-te de mingile
lui de foc violete și sari-i în cap (2 lovituri): se rostogolește jos în carapace, apoi sare înapoi pe turn.
Mingile tale de foc îl lovesc și ele (1 lovitură). Dacă pierzi o viață, Ghimpor revine doar cu viața rămasă.
După el urmează nivelele 21–29, mai grele, iar la nivelul 30 (*Întoarcerea lui Ghimpor*) îl înfrunți din nou,
mai puternic și mai rapid.

| Acțiune  | Telefon (landscape)              | PC              |
|----------|----------------------------------|-----------------|
| Mers     | butoanele ◀ ▶ (stânga-jos)       | ← → sau A / D   |
| Săritură | butonul ⤒ (dreapta-jos)          | Spațiu / ↑ / W  |
| Foc      | butonul cu flacără (cu puterea)  | X / J / Shift   |
| Pauză    | butonul ⏸ (sus)                  | P / Esc         |
| Sunet    | butonul 🔊 (sus-dreapta)         | M               |

- Ține apăsat butonul de săritură ca să sari mai sus; o atingere scurtă = săritură mică.
- Lovește de jos blocurile aurii: unele dau monede, altele **mărul de aur** 🍏.
  Prinde-l și Lumo crește mare: poate sparge cărămizile, iar dacă e lovit se micșorează în loc să piardă o viață.
- Unele blocuri ascund **cristalul de foc** 🔥: Lumo aruncă mingi de foc care doboară inamicii.
  Dacă e lovit, pierde puterea.
- Evită țepii și prăpăstiile. Ai 3 vieți; la fiecare 50 de monede primești o viață în plus.
- Steagurile mici sunt puncte de control. Pe gheață Lumo alunecă!
- Jocul ține minte cel mai departe nivel atins: din meniu poți alege **Continuă** (tasta C pe PC).
- Fiecare lume (și lupta cu șeful) are propria temă muzicală originală, sintetizată din cod.
- Cel mai bun scor se salvează local.

## Instalare pe telefon (PWA)

Deschide link-ul în Chrome (Android) sau Safari (iOS) → meniu → **Adaugă pe ecranul principal**.
Jocul rulează apoi pe tot ecranul și funcționează offline.

## Rulare locală

```sh
python3 -m http.server 8000   # apoi deschide http://localhost:8000
```

Adaugă `?fps` la URL pentru contorul de FPS.

## Structură

- `index.html` – pagina, meta viewport, înregistrarea service worker-ului
- `style.css` – ecran complet, fără scroll/zoom, overlay pentru orientare
- `game.js` – motorul jocului, cele 30 de nivele (array `LEVELS`), șeful Ghimpor, grafică, input, audio
- `manifest.json`, `sw.js`, `icon-*.png` – PWA / offline
