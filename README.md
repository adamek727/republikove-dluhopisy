# Dluhopis Republiky — průvodce a investiční kalkulačka

Nezávislý vzdělávací web o státních spořicích dluhopisech **Dluhopis Republiky**
(emise 15. 7. 2026, Ministerstvo financí ČR). Jedna statická stránka, bez buildu,
bez sledování.

**Živá verze:** https://adamek727.github.io/republikove-dluhopisy/

## Co obsahuje

- **Typy dluhopisů** — Fixní (step-up 3,5 → 6,5 %, ⌀ 4,544 % p.a.), Proti-inflační
  (CPI + prémie, strop 5 %, doplatek nadinflace ke splatnosti) a Flexi Bond
  (~repo ČNB, 3měsíční, likvidní), včetně přesného mechanismu výnosu.
- **Jak zacházet** — reinvestice, okna předčasného splacení (2. 5.–31. 5. → 15. 7.),
  splatnost, osvobození výnosu od daně z příjmů.
- **Kde koupit** — majetkový účet, Bankovní identita / Czech POINT, distributoři
  (Česká spořitelna, ČSOB), kdo smí nakupovat.
- **Kalkulačka** pro středně až silně pokročilého investora — počáteční i pravidelné
  vklady, jednorázové výběry, horizont 1–30 let, reinvestice, srovnání všech typů
  i spořicího účtu. Ukazuje nominální i **reálnou** (inflací očištěnou) hodnotu,
  ztrátu kupní síly a nominální i reálné IRR.
- **Inflace** — historická série ČSÚ 1994–2025, dlouhodobé průměry, cíl ČNB,
  simulace znehodnocení úspor.

## Datové zdroje

- Emisní podmínky Fixního a Proti-inflačního dluhopisu (MF ČR, emise 15. 7. 2026)
- Průměrná roční míra inflace, Český statistický úřad (ČSÚ), 1994–2025
- Inflační cíl České národní banky (ČNB)

## Spuštění lokálně

```bash
python3 -m http.server 8000
# otevři http://127.0.0.1:8000/
```

Nebo prostě otevři `index.html` v prohlížeči.

## Upozornění

Vzdělávací nástroj, **nikoli investiční poradenství** ani oficiální stránka státu.
Kalkulačka pracuje s modelovými předpoklady (roční krok, příspěvky na začátku roku,
zjednodušené odložení nadinflace). Sazby proti-inflačního a Flexi dluhopisu se mění
dle CPI a repo sazby ČNB — před investicí ověř aktuální parametry na
[dluhopisy.gov.cz](https://dluhopisy.gov.cz/).
