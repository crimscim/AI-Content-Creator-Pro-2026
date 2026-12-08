# AI-Content-Creator-Pro-2026 – oversikt

> **Status: tidlig prototype / plassholderkode.** Repoet inneholder ikke et fungerende produkt ennå.
> Denne filen er lagt til 2026-12-08 som standarddokumentasjon. Den beskriver hva som faktisk finnes i koden, ikke hva README-en lover.

## Hva repoet er ment å bli

AI-Powered Content Creator Pro - Generate, optimize and schedule content at scale for 2026

Se `README.md` for den opprinnelige produktbeskrivelsen. Funksjonene og prisene der er planer.

## Hva koden gjør i dag

`content_generator.py` har `generate_content(topic, content_type='blog')` som returnerer en fast tekst («AI-generated content about …») og en fast SEO-score på 92.

## Kjente mangler

- Ingen AI-modell er koblet til, og SEO-scoren er et fast tall.
- Pakkene i requirements.txt brukes ikke ennå.
- Ingen testdekning av logikk (bare syntakssjekk, se under).

## Slik kjører du

```bash
python3 -m venv .venv && source .venv/bin/activate
python content_generator.py
```

Nåværende kode importerer ingen eksterne pakker, så `pip install -r requirements.txt` er ikke nødvendig for å kjøre den. Pakkene er listet for planlagt videreutvikling.

## Struktur

```
├── content_generator.py
├── requirements.txt
│
├── .github/workflows/ci.yml   (ny, standardfil)
├── docs/OVERSIKT.md   (ny, standardfil)
├── tests/test_smoke.py   (ny, standardfil)
├── .gitignore   (ny, standardfil)
└── LICENSE   (ny, standardfil)
```

## Tester og CI

Røyktesten sjekker bare at filene har gyldig syntaks. Den kjører ikke koden.

```bash
python -m pip install pytest
python -m pytest -q tests
```

GitHub Actions kjører det samme ved hver push og pull request (`.github/workflows/ci.yml`).

## Veikart

- [ ] Koble til én tekstmodell med API-nøkkel fra miljøvariabel
- [ ] Lag en ekte SEO-sjekk eller fjern scoren
- [ ] Legg til tester med en falsk modell (mock)

## Lisens

MIT. Se `LICENSE`.
