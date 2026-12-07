# Shirtsleeves to shirtsleeves in Colombia

This is a case study on why some family fortunes last several generations and others are gone by the great-grandchildren, and on what the so-called "Rockefeller Waterfall" would look like if you tried to build it under Colombian law. Resumen en español: [RESUMEN_ES.md](RESUMEN_ES.md).

It is an educational analysis and not legal, tax or investment advice. Colombian law and UVT values change every year, so anyone actually structuring a family estate should sit down with an *abogado de familia/sociedades* and a *contador/asesor tributario* first.

Short version of what I found. The Vanderbilts didn't lose their money in a crash; they spent it and kept splitting it, and by 1973 a reunion of 120 descendants reportedly had no millionaire in the room. The "Waterfall" (loans from an undivided trust, refilled by life insurance) is real as a U.S. structure but I couldn't tie it to the Rockefellers in any primary source. And it can't be copied literally in Colombia because of Art. 1230 of the Código de Comercio and the forced-heirship rules. What does work in Colombia is keeping the assets together inside a family holding company while the shares pass to the heirs. My simulation also says something I didn't expect going in: how much the family spends each year matters more than any of the legal structure.

## Where this started

The prompt was an Instagram reel by [@lex42.co](https://www.instagram.com/reel/DdJ2GXbRzFz/) from September 11, 2026 (around 6,200 likes). The account posts Spanish-language legal and finance content for a Colombian audience. Its caption makes four points. Cornelius Vanderbilt died the richest man in the U.S., and by 1973 his 120 descendants included no millionaires. Rockefeller "did the opposite," and that approach is now sold in the U.S. as the Rockefeller Waterfall: an undivided fund, heirs who borrow from it under a promissory note with interest and a due date, and life insurance on every family member that refills the fund whenever someone dies. In Colombia this "as is, isn't possible" because of Art. 1230 C.Co., although the 20-year limit on fiducias was repealed (Ley 1328/2009) and half the estate is reserved for the children (Ley 1934/2018). The author also corrects their own use of *billonario*, since a Spanish *billón* is 10¹² and Rockefeller was really the first *mil-millonario* (USD 1B, around 1916).

Its comments are mostly variations of "¿Cómo se hace desde Colombia?", "¿Cómo se consigue una asesoría?" and "¿Qué patrimonio requieres?" The reel names the problem and stops there. I wanted to see how far the how-to could actually be taken.

## The Vanderbilts spent first and split second

| | |
|---|---|
| Founder | Cornelius "Commodore" Vanderbilt (1794–1877), shipping and railroads |
| Fortune at death | ~USD 100M in 1877, often described as more than the U.S. Treasury held |
| Succession | ~95% left to one son, William Henry, who roughly doubled it to ~USD 200M by 1885 |
| What went wrong | Gens 3–4: Fifth Avenue mansions, Newport "cottages" (The Breakers), yachts, Biltmore. The fortune was split among many heirs at each death, with no shared governance and no reinvestment discipline |
| Outcome | 1973 reunion at Vanderbilt University: 120 descendants, no millionaires (per A.T. Vanderbilt II) |

What surprised me is that the first succession did the opposite of splitting. Almost everything went to William Henry, and he grew it. The damage came later, from two forces acting at once:

```
annual spending  >  real return     →  the total shrinks
and division at every death         →  the shrinking total is split 3, 9, 27… ways
```

One caution on the famous reunion line. It comes from the family historian's own account in *Fortune's Children* (1989). It gets repeated everywhere, but I found no audit of tax or census records behind it, so I'd call it a well-sourced anecdote and not data.

## The Rockefellers pooled and governed

The documented part of the Rockefeller story is fairly plain. In 1934 John D. Rockefeller Jr. set up trusts for his six children, and a second set followed in 1952 for the grandchildren. Chase administered them and largely kept the principal away from the beneficiaries; the 1934 trusts reportedly run until the fourth generation dies out. On top of that sat a family office ("Room 5600" at Rockefeller Center) providing shared investment, tax, legal and concierge services, plus the philanthropy (the Rockefeller Foundation, the Rockefeller Brothers Fund) and regular family meetings meant to teach the next generation how to be stewards.

The "Rockefeller Waterfall" or "Rockefeller Method" pages are another matter. Nearly all of them come from life insurance sellers, and they describe policy loans, a whole life policy on each family member, and death benefits flowing back into the trust. None of the ones I read cites a primary Rockefeller document. The mechanism itself is legal in the U.S. through irrevocable life insurance trusts (ILITs) and dynasty trusts; the Rockefeller name on it is what lacks support.

Without the branding, the structure looks like this:

```
              ┌──────────────── Undivided pool (trust) ────────────────┐
              │  invested assets  +  cash value of life policies       │
              └───────▲─────────────────┬───────────────────▲──────────┘
     loan repayments  │                 │ loans (pagaré,    │ death benefit
     with interest    │                 │ interest, due     │ at each death
                      │                 ▼ date)             │
                 ┌────┴─────────────────────────┐   ┌───────┴───────────┐
                 │ family member: business,     │   │ policy on each    │
                 │ house, education             │   │ family member     │
                 └──────────────────────────────┘   └───────────────────┘
```

Life insurance isn't where the returns come from. After costs, policies usually earn less than a diversified portfolio. What insurance buys is cash at the exact moment a death happens, so neither the pool nor the heirs have to sell something in a hurry to pay taxes or buy out a sibling. I modeled it that way in the simulation: premiums leave the pool, earn a lower 3.5%, and come back at each generation's death.

## What Colombian law blocks

| Rule | What it says | Effect on the Waterfall |
|---|---|---|
| Art. 1230 num. 2, C.Co. | Bans fiducias "*en los cuales el beneficio se concede a diversas personas sucesivamente*" | Blocked. You can't name "children, then grandchildren, then great-grandchildren" as successive beneficiaries of one fiducia |
| Art. 1230 num. 1 | Bans secret fiduciary arrangements | Everything has to be on the record |
| ~~Art. 1230 num. 3~~ | ~~Maximum term of 20 years~~, repealed by Ley 1328/2009 art. 101 | Allowed. A fiducia can now run longer (Superfinanciera concept 2017-063175) |
| Ley 1934/2018 (arts. 1226, 1240, 1242 C.C.) | With legitimarios (descendants or ascendants), 50% of the net estate is *legítima rigorosa*. The other 50% is *libre disposición*. The *cuarta de mejoras* is no longer a forced share | Limits it. You can't lock 100% away from your children; at least half has to reach them |
| Arts. 1243–1245 C.C. (*acervo imaginario*) | Lifetime gifts get added back when legítimas are calculated | Limits it. Moving everything into a structure before death doesn't escape the legítima, and heirs can bring an *acción de reforma del testamento* |
| ET art. 314 (Ley 2277/2022) | Inheritances are *ganancia ocasional*, taxed at 15%. Exempt: 3,250 UVT per heir (ET art. 307) | Costs money. Each generation pays a tax the U.S. dynasty-trust version is designed to avoid |
| ET art. 303-1 | Life insurance payouts are exempt up to 3,250 UVT per beneficiary. The excess is taxed at 15% (the cap was 12,500 UVT before 2023; upheld in C-317/2025) | Insurance still helps with liquidity, but it is much less tax-efficient than in the U.S. |
| ET art. 35 | Loans between a company and its shareholders are presumed to earn at least the DTF (9.09% for 2026). No proof to the contrary is allowed | Paperwork. "Family loans" from a holding need real interest at or above that rate, or DIAN imputes it |

## What Colombian law allows

The workaround is to give the pool of assets its own legal personality. The heirs inherit shares in a company, which satisfies the legítima, and the company itself never gets divided. Ownership fragments; the buildings and businesses stay in one piece.

```
                       ┌──────────────────────────────┐
  Founder(s) ─────────▶│   FAMILY HOLDING  S.A.S.     │◀── statutes + shareholder agreement
  contribute assets    │  (Ley 1258 de 2008)          │◀── Protocolo de familia
                       │  real estate · companies ·   │
                       │  portfolio                   │
                       └──┬─────────────┬─────────────┘
         dividend policy  │             │ loans w/ pagaré, ≥ DTF (ET 35),
         (small, fixed)   │             │ collateral, repayment schedule
                          ▼             ▼
                    ┌───────────────────────────┐
                    │ Family members =          │
                    │ shareholders              │──── shares pass by will/succession
                    │ (ownership splits;        │     (legítima satisfied with shares)
                    │  assets don't)            │
                    └───────────▲───────────────┘
                                │ life insurance on parents → heirs
                                │ = cash to pay 15% GO tax and buy out
                                │   exits, with no fire sale
                       ┌────────┴──────────┐
                       │ Insurer           │
                       └───────────────────┘
   Optional: shares (or voting shares) held in a FIDUCIA MERCANTIL DE
   ADMINISTRACIÓN with CONCURRENT beneficiaries (no 20-yr cap since 2009).
```

Piece by piece, against the U.S. version:

| Waterfall element (U.S.) | Colombian equivalent | Legal hook | Caveats |
|---|---|---|---|
| Undivided dynasty trust | Family holding S.A.S. | Ley 1258/2008 | Corporate income tax plus dividend tax create drag. Count holding shares toward *impuesto al patrimonio* thresholds |
| Trustee controls distributions | Bylaws with transfer restrictions (up to 10 yrs, extendable), prior-approval clauses, right of first refusal, exclusion clauses; non-voting preferred shares to separate control from economics | Ley 1258 arts. 10–14, 24, 39 | Overly restrictive clauses may be challenged. Draft them carefully |
| Family governance | Protocolo de familia: family council, employment rules, dividend and loan policy, next-generation education | Supersociedades guidance; contractual | Only as strong as the family's buy-in. Review every 3–5 years |
| Heirs borrow, don't inherit | Shareholder loans with pagaré, collateral, schedule, interest ≥ DTF | ET art. 35; C.Co. títulos valores | Forgiven loans may be treated as dividends or gifts. Keep it real |
| Trust lasts generations | Fiducia mercantil de administración holding shares, no 20-yr cap | C.Co. 1226 ff.; Ley 1328/2009 | Beneficiaries must be concurrent, not successive. Where a beneficiary "class" crosses that line is a question for a lawyer |
| Insurance refills the pool | Life insurance on the parents, with heirs as beneficiaries, used to pay succession tax and buy out siblings who exit | ET art. 303-1 | Exempt only up to 3,250 UVT per beneficiary. If the holding is the beneficiary, ask how the corporate side is taxed |
| Avoid forced split | Will using the 50% libre disposición, plus a partition by will that assigns shares (art. 1375 C.C.) | Ley 1934/2018 | Can't impair legítimas. Lifetime gifts over 50 SMLMV need *insinuación* before a notary |

The Article 1230 line is the one I'd want a lawyer to look at hardest. A fiducia whose beneficiaries are "the shareholders of the holding, whoever they are at the time" is concurrent on paper, but it starts to look successive once you trace it across two deaths.

## Who should bother

All of this has fixed costs: bylaws, a protocol, the fiducia commission, yearly accounting and the holding's own tax filings. My rough guess (check it with an advisor) is that the full version makes sense for families with real estate or operating businesses worth several thousand million COP, or for anyone close to the *impuesto al patrimonio* threshold. For most families the useful Colombian version is much smaller. Write a will, since Ley 1934 lets you direct half of the estate. Buy term life insurance sized to cover the 15% ganancia ocasional plus succession costs. Keep shared property under a co-ownership agreement or a small S.A.S. so intestate succession doesn't chop it up. And spend less than the portfolio earns, which the next section shows is the part that actually decides the outcome.

## The simulation

[`simulation/dynasty_sim.py`](simulation/dynasty_sim.py) uses only the Python standard library. It follows real wealth per heir for 150 years (five generations, three children per heir, a 5% gross real return) under four models:

| Model | Annual leakage | Taxes at each death | Insurance |
|---|---|---|---|
| A. Split & spend (Vanderbilt) | 7% spending | 5% probate/frictions | — |
| B. US "Waterfall" | 2% net leakage + 0.75% fees | none (dynasty trust) | 1%/yr premiums @ 3.5% IRR |
| C. Colombia, planned (holding + protocol) | 2% dividends + 0.75% fees + 1% tax drag | 15% GO + 1% costs (insurance pays the tax) | 1%/yr premiums @ 3.5% IRR |
| D. Colombia, unplanned | 4% spending | 15% GO + 4% costs | — |

![Per-heir wealth chart](results/chart.svg)

<!-- generated by simulation/dynasty_sim.py; see results/summary.md -->
| Model | Gen 0 | Gen 1 (yr 30) | Gen 2 (yr 60) | Gen 3 (yr 90) | Gen 4 (yr 120) | Gen 5 (yr 150) |
|---|---:|---:|---:|---:|---:|---:|
| A. Split & spend (Vanderbilt) | 100.00 | 17.27 | 2.98 | 0.52 | 0.09 | 0.02 |
| B. Pooled + loans + insurance (US) | 100.00 | 68.79 | 47.31 | 32.55 | 22.39 | 15.40 |
| C. Holding SAS + protocol (Colombia) | 100.00 | 45.54 | 20.74 | 9.44 | 4.30 | 1.96 |
| D. No structure (Colombia) | 100.00 | 36.66 | 13.44 | 4.93 | 1.81 | 0.66 |
| *Heirs alive* | 1 | 3 | 9 | 27 | 81 | 243 |

The biggest gap in the table has nothing to do with law. Model D has no structure at all and still ends about 30 times better off than A, only because it spends 4% a year instead of 7%. Once spending runs above the return, no bylaw or fiducia saves the fortune.

But structure does matter, just less. Pooling plus governance is worth about 3x in Colombia by the fifth generation (C against D), and most of that comes from avoiding the costs of fragmentation and from holding the payout down. The U.S. dynasty trust then beats the Colombian holding by about 8x (B against C), which is the 15% succession tax and the corporate drag compounding over five deaths. That's why I keep saying insurance in Colombia is a liquidity tool; there isn't a tax arbitrage to exploit.

And per-heir wealth falls in every model, because the family triples each generation. To keep each heir's share flat at three children per heir, the pool would need to grow about 3.7% a year in real terms after every cost and payout. Even the Rockefellers didn't manage that per person. What lasted was the collective fortune and the institutions around it.

To try other assumptions, edit `MODELS` and `GLOBAL` in the script and run:

```bash
python3 simulation/dynasty_sim.py
```

## Checking the reel's claims

| Claim (reel) | Verdict | Notes |
|---|---|---|
| Vanderbilt was the richest American at death (1877) | Broadly accepted | ~USD 100M |
| 1973 reunion: 120 descendants, no millionaire | Single source | A.T. Vanderbilt II, *Fortune's Children* |
| Lost to spending and splitting, not bankruptcy | Holds up | Consistent across histories |
| Rockefeller used the "Waterfall" (loans + insurance) | Unverified | Documented: 1934/1952 trusts and family office. The insurance part is marketing |
| Art. 1230 C.Co. bans successive-beneficiary fiducias | Correct | Numeral 2, still in force |
| 20-year fiducia cap repealed by Ley 1328/2009 | Correct | Art. 101; Superfinanciera concept 2017 |
| Ley 1934/2018: half reserved for children | Correct, with nuance | Reserved for *legitimarios*: descendants, or ascendants if there are none |
| Rockefeller first to USD 1B (~1916) | Commonly cited | Author's *billón* correction is right |

## What this leaves out

The simulation assumes constant returns, so there's no volatility and no sequence risk. Real families also deal with divorce, failed businesses and plain conflict, and those are the main reasons family protocols exist in the first place. The Colombian tax figures follow Ley 2277/2022 as it stands in 2026, and Colombia reforms its tax code often. I also left offshore structures out on purpose; for Colombian tax residents a foreign trust or holding triggers the ECE regime, foreign-asset reporting and *patrimonio* tax, which is specialist territory.

## Sources

- Reel: [@lex42.co on Instagram](https://www.instagram.com/reel/DdJ2GXbRzFz/)
- Vanderbilt: [Financial Advisor Magazine, "Shirtsleeves to shirtsleeves: the ultimate case study"](https://www.fa-mag.com/news/shirtsleeves-to-shirtsleeves--the-ultimate-case-study-23710.html) · [Grunge, "How the Vanderbilt family lost their entire fortune"](https://www.grunge.com/302542/how-the-vanderbilt-family-lost-their-entire-fortune/) · Arthur T. Vanderbilt II, *Fortune's Children* (1989)
- Rockefeller trusts: [Wikipedia, Rockefeller family](https://en.wikipedia.org/wiki/Rockefeller_family)
- Art. 1230 C.Co.: [leyes.co](https://leyes.co/codigo_de_comercio/1230.htm) · [Superfinanciera, Concepto 2017-063175](https://ambitojuridico.com/sites/default/files/BancoMedios/Archivos/cpto-63175-17.pdf) · [Superfinanciera, Contrato de fiducia mercantil](https://www.superfinanciera.gov.co/publicaciones/18604)
- Ley 1934/2018: [Rama Judicial (full text)](https://sidn.ramajudicial.gov.co/SIDN/NORMATIVA/TEXTOS_COMPLETOS/7_LEYES/LEYES%202018%20(1877-)/Ley%201934%20de%202018%20(Reforma%20el%20C%C3%B3digo%20Civil).pdf) · [Notaría 19 de Bogotá, cuarta de mejoras](https://www.notaria19bogota.com/que-es-la-cuarta-de-mejoras-y-de-libre-disposicion/)
- Ganancia ocasional and insurance: [Gerencie, indemnizaciones por seguro de vida](https://www.gerencie.com/indemnizaciones-por-seguro-de-vida-son-exentas.html) · [Siempre al Día, ganancias ocasionales](https://siemprealdia.co/colombia/impuestos/ganancias-ocasionales-en-la-declaracion-de-renta/) · [Corte Constitucional C-317/2025 (communiqué)](https://www.ambitojuridico.com/sites/default/files/2025-07/Com-Sent-C-317-25.pdf)
- Presumed interest: [Actualícese, tasa 2026](https://actualicese.com/tasa-para-liquidar-rendimientos-presuntivos-en-2026/) · [Accounter, Decreto 0898 de 2026](https://accounter.co/normatividad/decreto-0898-de-2026-interes-presunto-y-componente-inflacionario-aplicable-al-ag-2025-y-2026)

Started from [@lex42.co's reel](https://www.instagram.com/reel/DdJ2GXbRzFz/), September 11, 2026.
