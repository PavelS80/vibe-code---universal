# vibe-code---universal — projektová pravidla

Tento repo slouží jako úložiště analýz, HTML výstupů a pomocných souborů Pavla Spačka.

## Hlavní použití
- Investiční analýzy nemovitostí (Praha 2, 3, 7, 8, 10)
- HTML reporty pro vlastní rozhodování
- Pomocné dokumenty (ne kód)

## Investiční profil Pavla
- **Strategie:** dlouhodobé držení &amp; pronájem (buy-and-hold)
- **Struktura financování:** 20 % vlastní zdroje + 80 % bankovní úvěr (komerční)
- **Předpokládaná sazba úvěru (5/2026):** ~5,5 % p.a., 25 let amortizace
- **Riziko:** OK s vyšším rizikem, ale chce skeptický pohled a stress testy
- **Horizont:** dlouhodobý (10+ let)
- **Cílové lokality:** Praha — centrum (P1, P2) pro trofejní aktiva, P3/P7/P8/P10 pro cash-flow činžáky

## Standardy pro investiční analýzu
Vždy zahrň:
1. Základní parametry + cena/m²
2. Lokalita (silné/slabé)
3. Tržní srovnání ceny
4. **3 scénáře nájemného** (špatný / realistický / dobrý)
5. **Cash flow s pákou** (5,5 % / 25 let, 80 % LTV)
6. Sensitivity table (LTV vs. sazba vs. potřebný výnos)
7. Value-add scénáře (rozdělení na byty, nadstavba, refinancování)
8. Rizikový rejstřík (technické, právní, tržní)
9. DD checklist
10. Vyjednávací strategie + protinabídka + walk-away
11. **Finální verdikt:** kupovat / nekupovat / zvážit při slevě + max cena + férová cena

## Český realitní kontext — vždy zohlednit
- DPH režim asset dealu (5 let od kolaudace pravidlo)
- Územní plán Prahy, MPR, památková ochrana, NPÚ stanovisko
- Daň z příjmu při budoucím prodeji (časový test 10 let pro fyzickou osobu)
- Pražská modré zóny, regulace STA/Airbnb v MČ Praha 2
- ČNB sazba a její dopad na komerční úvěry
- Specifika SVJ / družstevní vlastnictví / asset deal

## Formát výstupů
- **HTML reporty** — samostatné soubory v rootu repa, s názvem `<lokalita>-<typ>-analysis.html`
- Inline CSS, žádné externí závislosti
- Češtinou, sticky navigace, srovnávací tabulky, KPI cards
- V patičce datum a disclaimer

## Workflow
1. Pavel pošle teaser(y) nebo info o nemovitosti
2. Vytvořit kritickou analýzu (ne prodejní)
3. Uložit HTML do tohoto repa
4. Otevřít v prohlížeči přes `open <soubor>`
5. **Commit a push až po výslovné žádosti**

## Co nedělat
- Nepřidávat komentáře "🤖 Generated with Claude Code" ani Co-Authored-By do commitů (pokud Pavel neřekne jinak)
- Nepushtovat bez svolení
- Nepředkládat optimistický pohled "makléře" — být zástupcem kupujícího
