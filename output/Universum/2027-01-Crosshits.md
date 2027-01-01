# Universum 2027-01 — Crosshits

## Lauf-Übersicht 2027-01

- **Stichtag:** 2027-01 · **Universum:** 1502 (S&P 500 / S&P 400 / STOXX 600)
- **STOXX-Quellstufe:** ishares-b
- **Datenbasis:** yfinance (Kurs/Vol/Fundamentals) · SEC EDGAR (Filings; DEF-14A/Form-4 nur US-Filer)

| Stufe | rein | raus | übrig |
|---|---|---|---|
| Universum | 1502 | 0 | 1502 |
| Resolution | 1502 | 231 | 1271 |
| Basis-Gates | 1271 | 425 | 846 |
| EDGAR-Gates | 846 | 8 | 838 |
| Scoring | 838 | 0 | 838 |
| Crosshits | 838 | 787 | 51 |

**Review-Flags: 238** (Aufschlüsselung in `2027-01-dropouts.csv`)

> Tool A ist ein Drei-Achsen-Screen: growth, profitability, resilience werden datengedeckt 0–5 bewertet — evidenzpflichtig: jeder Score ≥4.0 zitiert eine Kennzahl. management wird upstream im EDGAR-Gate geprüft, innovation ist auf den Deep Dive verschoben — beide zählen nicht als Crosshit-Treffer. Crosshit = ≥3 der drei aktiven Achsen ≥4.0. Hinweis: Das Gate ist bewusst locker — die Survivor sind durch die Negativ-Filter vorselektiert überdurchschnittlich, daher klumpen die Merit-Scores; gearbeitet wird mit der gerankten Top-Liste, nicht dem Gate-Count. Kalibrierte Selektivität folgt mit sektor-relativem (Perzentil-)Scoring.

*Schwelle: Score ≥4.0 in ≥3 Dimensionen*

| # | Ticker | Name | Sektor | Crosshits | Dimensionen | Ø Score | Stetigkeit |
|---|---|---|---|---|---|---|---|
| 1 | DECK  | Deckers Outdoor Corporation | Consumer Cyclical | 3 | growth, profitability, resilience | 5.0 | 4.67 |
| 2 | GTT.PA  | GAZTRANSPORT & TECHNIGAZ | Energy | 3 | growth, profitability, resilience | 5.0 | n/a ∅ |
| 3 | ACLN.SW  | ACCELLERON N | Industrials | 3 | growth, profitability, resilience | 4.67 | n/a ∅ |
| 4 | ANET  | Arista Networks, Inc. | Technology | 3 | growth, profitability, resilience | 4.67 | 4.0 |
| 5 | EVO.ST  | Evolution AB | Consumer Cyclical | 3 | growth, profitability, resilience | 4.67 | n/a ∅ |
| 6 | GAW.L  | GAMES WORKSHOP GROUP PLC ORD 5P | Consumer Cyclical | 3 | growth, profitability, resilience | 4.67 | n/a ∅ |
| 7 | MYCR.ST  | Mycronic AB | Industrials | 3 | growth, profitability, resilience | 4.67 | n/a ∅ |
| 8 | NOVO-B.CO  | Novo Nordisk B A/S | Healthcare | 3 | growth, profitability, resilience | 4.67 | n/a ∅ |
| 9 | NVDA  | NVIDIA Corporation | Technology | 3 | growth, profitability, resilience | 4.67 | 4.0 |
| 10 | QLYS  | Qualys, Inc. | Technology | 3 | growth, profitability, resilience | 4.67 | 4.67 |
| 11 | RAA.DE  | RATIONAL AG                   I | Industrials | 3 | growth, profitability, resilience | 4.67 | n/a ∅ |
| 12 | RDDT  | Reddit, Inc. | Communication Services | 3 | growth, profitability, resilience | 4.67 | n/a ↧ |
| 13 | RMS.PA  | HERMES INTL | Consumer Cyclical | 3 | growth, profitability, resilience | 4.67 | n/a ∅ |
| 14 | RMV.L  | RIGHTMOVE PLC ORD 0.1P | Communication Services | 3 | growth, profitability, resilience | 4.67 | n/a ∅ |
| 15 | ADBE  | Adobe Inc. | Technology | 3 | growth, profitability, resilience | 4.33 | 4.67 |
| 16 | ADYEN.AS ⚠~ | ADYEN | Technology | 3 | growth, profitability, resilience | 4.33 | n/a ∅ |
| 17 | ARGX.BR  | ARGENX SE | Healthcare | 3 | growth, profitability, resilience | 4.33 | n/a ∅ |
| 18 | ASML.AS  | ASML HOLDING | Technology | 3 | growth, profitability, resilience | 4.33 | n/a ∅ |
| 19 | AUTO.L  | AUTOTRADER GROUP PLC ORD 1P | Communication Services | 3 | growth, profitability, resilience | 4.33 | n/a ∅ |
| 20 | DOCS  | Doximity, Inc. | Healthcare | 3 | growth, profitability, resilience | 4.33 | 4 |
| 21 | EW  | Edwards Lifesciences Corporatio | Healthcare | 3 | growth, profitability, resilience | 4.33 | 4.0 |
| 22 | FTNT ⚠~ | Fortinet, Inc. | Technology | 3 | growth, profitability, resilience | 4.33 | 4.67 |
| 23 | IPN.PA  | IPSEN | Healthcare | 3 | growth, profitability, resilience | 4.33 | n/a ∅ |
| 24 | ISRG  | Intuitive Surgical, Inc. | Healthcare | 3 | growth, profitability, resilience | 4.33 | 4.33 |
| 25 | KOG.OL  | KONGSBERG GRUPPEN | Industrials | 3 | growth, profitability, resilience | 4.33 | n/a ∅ |
| 26 | LOPE  | Grand Canyon Education, Inc. | Consumer Defensive | 3 | growth, profitability, resilience | 4.33 | 4.0 |
| 27 | MEDP  | Medpace Holdings, Inc. | Healthcare | 3 | growth, profitability, resilience | 4.33 | 4.67 |
| 28 | MNST  | Monster Beverage Corporation | Consumer Defensive | 3 | growth, profitability, resilience | 4.33 | 4.67 |
| 29 | ORNBV.HE  | Orion Corporation B | Healthcare | 3 | growth, profitability, resilience | 4.33 | n/a ∅ |
| 30 | RACE.MI  | FERRARI | Consumer Cyclical | 3 | growth, profitability, resilience | 4.33 | n/a ∅ |
| 31 | AENA.MC  | AENA, S.M.E., S.A. | Industrials | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |
| 32 | ALK-B.CO  | ALK-Abelló B A/S | Healthcare | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |
| 33 | ALLE  | Allegion plc | Industrials | 3 | growth, profitability, resilience | 4.0 | 4.33 |
| 34 | BEAN.SW  | BELIMO N | Industrials | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |
| 35 | BELA.AT  | JUMBO S.A. | Consumer Cyclical | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |
| 36 | CPRT  | Copart, Inc. | Industrials | 3 | growth, profitability, resilience | 4.0 | 4.67 |
| 37 | CTAS  | Cintas Corporation | Industrials | 3 | growth, profitability, resilience | 4.0 | 5 |
| 38 | DPLM.L  | DIPLOMA PLC ORD 5P | Industrials | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |
| 39 | FAST  | Fastenal Company | Industrials | 3 | growth, profitability, resilience | 4.0 | 5 |
| 40 | G24.DE  | Scout24 SE                    N | Communication Services | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |
| 41 | GOOG  | Alphabet Inc. | Communication Services | 3 | growth, profitability, resilience | 4.0 | 4.67 |
| 42 | GOOGL  | Alphabet Inc. | Communication Services | 3 | growth, profitability, resilience | 4.0 | 4.67 |
| 43 | INTU  | Intuit Inc. | Technology | 3 | growth, profitability, resilience | 4.0 | 4.67 |
| 44 | ITX.MC  | INDUSTRIA DE DISE...O TEXTIL S. | Consumer Cyclical | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |
| 45 | LPP.WA  | LPP C.XWAR PLN | Consumer Cyclical | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |
| 46 | MSFT  | Microsoft Corporation | Technology | 3 | growth, profitability, resilience | 4.0 | 5 |
| 47 | NOVN.SW  | NOVARTIS N | Healthcare | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |
| 48 | OR.PA  | L'OREAL | Consumer Defensive | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |
| 49 | PNDORA.CO  | Pandora A/S | Consumer Cyclical | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |
| 50 | REC.MI  | RECORDATI ORD | Healthcare | 3 | growth, profitability, resilience | 4.0 | n/a ∅ |

> **Stetigkeit** = vierte Achse ueber bis zu zehn Jahre EDGAR-Jahreszahlen (Rueckgangsjahre, Margeneinbruch vom Hoch, schlechteste Nettomarge). **20 von 50** Titeln dieser Liste sind bewertet; `n/a` heisst nicht bewertbar und wird weder belohnt noch bestraft: `∅` kein SEC-Registrant, `↧` Reihe kuerzer als sieben Jahre, `⊘` kein Konzept getroffen. Bei sieben bis neun Jahren ist der Hoechstwert 4.

> **Preisnehmer** zaehlen nicht als Crosshits. **7** Titel haetten die Schwelle sonst erreicht; sie stehen im Abschnitt *Am Preisnehmer-Ausschluss gescheitert*.

## Am Stetigkeits-Gate gescheitert

> Diese Titel erreichen auf den drei Achsen die Schwelle, ihre **gemessene** Stetigkeit liegt aber unter 4.0. Sie sind **keine** Crosshits und zaehlen im Funnel nicht mit; sie stehen hier, damit die Entscheidung sichtbar bleibt.

| # | Ticker | Name | Sektor | Crosshits | Dimensionen | Ø Score | Stetigkeit |
|---|---|---|---|---|---|---|---|
| 1 | HL  | Hecla Mining Company | Basic Materials | 3 | growth, profitability, resilience | 5.0 | 2.33 |
| 2 | LLY  | Eli Lilly and Company | Healthcare | 3 | growth, profitability, resilience | 5.0 | 3.67 |
| 3 | MU  | Micron Technology, Inc. | Technology | 3 | growth, profitability, resilience | 5.0 | 1.33 |
| 4 | PLTR  | Palantir Technologies Inc. | Technology | 3 | growth, profitability, resilience | 5.0 | 2.67 |
| 5 | BKNG ⚠~ | Booking Holdings Inc. Common St | Consumer Cyclical | 3 | growth, profitability, resilience | 4.67 | 3.33 |
| 6 | EXEL  | Exelixis, Inc. | Healthcare | 3 | growth, profitability, resilience | 4.67 | 2.67 |
| 7 | HALO  | Halozyme Therapeutics, Inc. | Healthcare | 3 | growth, profitability, resilience | 4.67 | 2.0 |
| 8 | IDCC  | InterDigital, Inc. | Technology | 3 | growth, profitability, resilience | 4.67 | 2.67 |
| 9 | NEM  | Newmont Corporation | Basic Materials | 3 | growth, profitability, resilience | 4.67 | 1.33 |
| 10 | RMBS  | Rambus, Inc. | Technology | 3 | growth, profitability, resilience | 4.67 | 1.67 |
| 11 | ABNB ⚠~ | Airbnb, Inc. | Consumer Cyclical | 3 | growth, profitability, resilience | 4.33 | 2.0 |
| 12 | APP  | Applovin Corporation | Communication Services | 3 | growth, profitability, resilience | 4.33 | 3.0 |
| 13 | AVGO  | Broadcom Inc. | Technology | 3 | growth, profitability, resilience | 4.33 | 3.33 |
| 14 | CELH  | Celsius Holdings, Inc. | Consumer Defensive | 3 | growth, profitability, resilience | 4.33 | 2.67 |
| 15 | EXPE  | Expedia Group, Inc. | Consumer Cyclical | 3 | growth, profitability, resilience | 4.33 | 2.0 |
| 16 | META  | Meta Platforms, Inc. | Communication Services | 3 | growth, profitability, resilience | 4.33 | 3.67 |
| 17 | NBIX  | Neurocrine Biosciences, Inc. | Healthcare | 3 | growth, profitability, resilience | 4.33 | 3.33 |
| 18 | ADSK  | Autodesk, Inc. | Technology | 3 | growth, profitability, resilience | 4.0 | 3.67 |
| 19 | ANF  | Abercrombie & Fitch Company | Consumer Cyclical | 3 | growth, profitability, resilience | 4.0 | 3.33 |
| 20 | DXCM  | DexCom, Inc. | Healthcare | 3 | growth, profitability, resilience | 4.0 | 3.33 |
| 21 | MANH  | Manhattan Associates, Inc. | Technology | 3 | growth, profitability, resilience | 4.0 | 3.33 |
| 22 | RL  | Ralph Lauren Corporation | Consumer Cyclical | 3 | growth, profitability, resilience | 4.0 | 3.0 |

## Am Preisnehmer-Ausschluss gescheitert

> Diese Titel erfuellen alle Bedingungen eines Crosshits (Achsen und, wo gemessen, Stetigkeit), verkaufen aber zu einem Preis, den sie nicht setzen (Rohstoffe, Speicherchips). In einem Preiszyklus faerben sich alle drei Achsen gleichzeitig gruen, ohne dass sich am Geschaeft etwas geaendert haette. Sie sind **keine** Crosshits und zaehlen im Funnel nicht mit; Scores und Perzentile sind unveraendert. Sie stehen hier, damit das Urteil sichtbar bleibt. Grundlage ist `data/price_takers.json` (yfinance-`industry`, bewusst grob; `Override` = per Ticker benannt).

| # | Ticker | Name | Sektor | Crosshits | Dimensionen | Ø Score | Stetigkeit | Grund |
|---|---|---|---|---|---|---|---|---|
| 1 | EDV.L  | ENDEAVOUR MINING PLC ORD USD0.0 | Basic Materials | 3 | growth, profitability, resilience | 5.0 | n/a ∅ | Gold |
| 2 | FRES.L  | FRESNILLO PLC ORD USD0.50 | Basic Materials | 3 | growth, profitability, resilience | 5.0 | n/a ∅ | Other Precious Metals & Mining |
| 3 | PAF.L  | PAN AFRICAN RESOURCES PLC ORD 1 | Basic Materials | 3 | growth, profitability, resilience | 5.0 | n/a ∅ | Gold |
| 4 | RGLD  | Royal Gold, Inc. | Basic Materials | 3 | growth, profitability, resilience | 4.67 | n/a ↧ | Gold |
| 5 | SNDK  | Sandisk Corporation | Technology | 3 | growth, profitability, resilience | 4.67 | n/a ↧ | Override |
| 6 | HOC.L  | HOCHSCHILD MINING PLC ORD 1P | Basic Materials | 3 | growth, profitability, resilience | 4.33 | n/a ∅ | Other Precious Metals & Mining |
| 7 | ANTO.L  | ANTOFAGASTA PLC ORD 5P | Basic Materials | 3 | growth, profitability, resilience | 4.0 | n/a ∅ | Copper |
