# Akademia Skrzatów — niepubliczne przedszkole i żłobek (strona pokazowa)

Strona-wizytówka z portfolio prac pokazowych. Fikcyjna, kameralna placówka
z Poznania (żłobek 1–3 + przedszkole 3–6). Wszystkie dane (adres, telefony,
ceny, opinie) są zmyślone, ale realistyczne.

## Styl

Playful kolaż „kredkowy" — jak wyklejanka z bloku technicznego zrobiona przez
projektanta: kartki przypięte taśmą klejącą, obrócone naklejki, ręczne
faliste podkreślenia, plan dnia zawieszony na sznurku z klamerkami, pływające
bloby i gwiazdki SVG. Asymetria i nachodzące na siebie elementy zamiast
równych siatek.

- **Paleta:** kremowy papier `#FFF8EC` + kredki: czerwień `#F0544F`, żółć
  `#FFC145`, zieleń `#5FA052`, błękit `#3E7CB1`, róż `#EF6FA2`, „czarna
  kredka" `#2A241C`.
- **Fonty (Google Fonts):** Baloo 2 (display 700/800) + Karla (body).

## Sekcje

hero-kolaż • o nas • grupy wiekowe • plan dnia (sznurek z przypinkami) •
zajęcia dodatkowe (chmura naklejek) • wyżywienie • cennik (nachodzące kartki) •
opinie rodziców • rekrutacja w 3 krokach • kontakt z mapą • stopka.

## Stack

Astro 5 + Tailwind CSS 4 (`@tailwindcss/vite`), one-page z kotwicami,
reveal przy scrollu, działające menu mobilne.

## Komendy

```bash
npm install
npm run dev      # podgląd lokalny
npm run build    # build produkcyjny do dist/
```

## Hosting

Deploy na Vercel (framework Astro wykrywany automatycznie: `astro build` → `dist`).
