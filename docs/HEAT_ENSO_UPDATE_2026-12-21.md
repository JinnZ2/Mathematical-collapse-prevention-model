# Heat, the 2026 El Niño, and a phase-change hypothesis: update with gaps (2026-12-21)

```
record   newest findings on heat and El Niño, one hypothesis, and gaps. No new claim of fact.
tags     OBSERVED (read at source) · SECONDARY (read in a report of the source) ·
         DERIVED · PROPOSED · HYPOTHESIS · VOID (not checked, or no data)
depth    FULL_TEXT · SECTION · ABSTRACT · STORED_COPY (fetch tool's stored copy, dated)
```

## 1. Corrections made in this change (code and docs; old text kept beside)

| where | was | now | source, depth |
|---|---|---|---|
| `src/measurement/early_warning.py` docstring, line ~45, warning text; `docs/FALSIFICATION_LOG.md`; `README.md` | "generic-EWS detection ~67.8%", "Nature Ecology & Evolution", "~32% miss rate", warnings "catch roughly 68% of real transitions" | the share of *published studies* reporting positive EWS performance; journal is *Earth System Dynamics* 15:1117-1135. Not a detection rate; failures are less often published | Dakos et al. 2024 ("Of all studies, 67.8 % reported a positive performance of all 65 reclassified early warnings"), STORED_COPY 2026-12-20 |
| docstring AMOC line | 2057 [2025-2095] | the window was revised to 2037-2109 in a correction; with model, fit, fingerprint and data uncertainty propagated, tipping times span millennia (Bayesian 95% range 2055-2512, median 2122) | Morr et al. 2026, arXiv 2604.20341, FULL_TEXT (main + methods) |

```
also from Morr et al. 2026: HadISST1 infilling damps variance in the sparse early record, so a
rising-variance trend can be partly artificial. That bears on any early-warning reading of an
infilled historical series, this module's included (DERIVED).
tests: 413 pass after the change (python3 -m unittest discover tests). The pinned phrase
"not evidence of safety" is kept.
```

## 2. Heat: what the newest records show

| finding | value | source, depth |
|---|---|---|
| global mean temperature 2025 | 1.43 ± 0.13 °C above 1850-1900; 2024 warmest at ~1.55 °C | WMO *State of the Global Climate 2025* (released 2026-03-23), SECONDARY |
| ocean heat content (upper 2000 m) | highest since records began ~1960; each of the past nine years a record | same, SECONDARY |
| ocean warming rate | 11.0-12.2 ZJ/yr; 2005-2025 rate more than twice 1960-2005 | same, SECONDARY |
| Earth's energy imbalance | about doubled, 0.5 ± 0.2 to 1.0 ± 0.2 W/m² | Loeb et al. 2024, *Surveys in Geophysics*, ABSTRACT |
| energy imbalance, two periods | 0.6 to 1.2 W/m² (2001-14 vs 2015-23); 1.85 W/m² Aug 2022-Jul 2023 | Allan et al. 2025, *Environ. Res. Lett.*, ABSTRACT |
| CERES trend 2001-2025 | +0.451 ± 0.196 W/m² per decade | Meftah et al. 2026, *Remote Sensing*, ABSTRACT |
| latest | "more than doubled since 2000"; recent anomalies eased with an unprecedented rise in outgoing longwave | Loeb 2026, EGU abstract, ABSTRACT |
| deep ocean below 2000 m | VOID. Not read today. Where to look: Deep Argo floats; NOAA NCEI ocean heat content products | VOID |

## 3. The 2026 El Niño

| finding | value | source, depth |
|---|---|---|
| status 2026-10-08 | El Niño Advisory; "strong-to-very strong El Niño likely through January-March 2027"; monthly Niño-3.4 +2.1 °C; "Chances remain high for a historic event that would exceed the strength of previous El Niño events dating back to 1950" | NOAA CPC ENSO Diagnostic Discussion, STORED_COPY 2026-10-26 |
| historic-event odds (3-month RONI ≥ +2.5 °C), Oct 8 | SON 54% · OND 83% · NDJ 70% | same |
| status 2026-12-10 | Nov Niño-3.4 +2.3 °C (Oct +2.5 °C); very strong NDJ 96%; historic NDJ ~25% (down from ~60%); peak in the next month or two; ENSO-neutral AMJ 58% | CPC Dec 10 discussion via watchers.news 2026-12-10, SECONDARY |
| baseline | strength measured on RONI, which is adjusted for broader tropical ocean warming | same, SECONDARY |
| PDO during the event | −2.2 in Oct 2026; past very strong events had PDO near 0 or positive | 4billionyearson.org blog, SECONDARY · VERIFY at NOAA PDO index |
| weekly Niño-3.4 | +3.4 °C late Nov 2026, highest since 1981 | same blog, SECONDARY · VERIFY at CPC weekly data |
| warm water volume | record, Aug 2026 | same blog, SECONDARY · VERIFY at NOAA PMEL |

## 4. HYPOTHESIS (owner): this El Niño may be a phase change, not a strong event

Owner, voice, 2026-12-21: "how this El Nino is showing its ways different than any other El
Ninos, and how it might actually be a phase change. Never before have we sat there and seen the
things that we are seeing, and so the things going after, how much it's going to deviate is going
to be obviously a different shape."

```
H1  the 2026-27 event is a shift in the state of the Pacific coupled system, not a large draw
    from the old distribution                                          HYPOTHESIS (owner)
H2  if H1 holds, what follows the event deviates in shape, not only in size: return paths,
    teleconnections and the ENSO cycle itself change                   HYPOTHESIS (owner)
```

What would tell a phase change from a strong event (tests, PROPOSED):

| id | test | data that exists | open |
|---|---|---|---|
| P1 | does the event sit outside the old distribution on more than one axis at once (Niño-3.4, PDO sign, warm water volume, energy imbalance)? | CPC, NOAA PDO, PMEL WWV, CERES | joint-axis test not run |
| P2 | after the event: does the system return to the pre-2023 mean and variance, or settle elsewhere? Track lag-1 autocorrelation and variance of Niño-3.4 and PDO through 2027-2029 | same series | needs years after the event; this module's `critical_slowing_down` can read them, with the infilling caveat in §1 |
| P3 | PDO-ENSO phase relation: very strong events with strongly negative PDO have no past case in the record read here | NOAA PDO index | VERIFY the −2.2 reading; count past cases |
| P4 | does ONI-vs-RONI divergence keep growing? A baseline that moves with warming can hide a level shift (cf. shifting baselines, CEED long-span gaps) | CPC ONI and RONI | not computed |
| P5 | could the observed trend in ENSO amplitude, period and skewness come from internal variability? One study finds observed trends since 1955 arise from internal variability in 10% of simulations, and gives detectability thresholds | Han, Vialard, Fedorov, Kim, arXiv 2608.26767 (2026-08-27), ABSTRACT | apply its thresholds to the 2026 event |
| P6 | limits of early warning for this question: multistability and non-equilibrium systems can shift without the classic slowing-down signal | Lohmann, arXiv 2609.10378 v2 (2026-11-11), ABSTRACT | read full text |

```
status    HYPOTHESIS. Nothing here confirms or rejects it. Every test above is open.
not read  arXiv 2603.03458 (Rise and Fall of ENSO); arXiv 2512.22678 (climate change alters
          teleconnections). Listed, not read.
```

## 5. GAP: deep-past analogs from rock and sediment (owner, 2026-12-21)

Owner: "we're going to need to figure out who's doing the actual rock studies that would be
anything adjacent to this that we could infer off of ... So point out the gaps on that aspect in
the climate, and pointers as to where to find."

| analog | what it shows (sourced) | who / where (starting points) | status |
|---|---|---|---|
| PETM, ~56 Ma | ~5 K global surface warming, several thousand Pg C released; "widely considered the best analog" | Zeebe 2025, EGU abstract, ABSTRACT | the closest-studied hyperthermal |
| PETM release rate vs now | onset emissions "much slower than anthropogenic emissions" | Zeebe et al. 2016, *Nature Geoscience*, ABSTRACT | |
| | modern rates "some 9-10 times higher" than PETM onset | Gingerich 2019, *Paleoceanography and Paleoclimatology*, ABSTRACT | |
| | PETM rate estimates span orders of magnitude, from ≪1 Pg C/yr to above today's ~10 Pg C/yr; onset duration is the main unknown | Kirtland Turner 2018, *Phil. Trans. R. Soc. A*, ABSTRACT | rate comparison is OPEN, not settled |
| | a precursor release before the PETM onset may be closer to today's in mass and rate | Babila et al. 2022, *Science Advances*, ABSTRACT | |
| other hyperthermals (Eocene) | VOID | Phil. Trans. A discussion issue "Hyperthermals" (2018) holds several | not read |
| Eemian (last interglacial) | VOID | not searched today | |
| mid-Pliocene warm period | VOID | not searched today | |
| Holocene abrupt events | VOID | not searched today | |

```
gap      no source read today links a past analog to ENSO behaviour (did ENSO change state during
         the PETM or the Pliocene?). That is the link the phase-change hypothesis needs.   OPEN
where    data archives to check: PANGAEA (confirmed holding paleo-shell data, §6); NOAA NCEI
         Paleoclimatology; IODP core repositories; PAGES working groups. Only PANGAEA was
         confirmed today; the rest are pointers to VERIFY.
```

## 6. GAP: ocean temperatures carried into archaeological deposits (owner's angle)

Owner: "archaeology, is there ocean temperatures that are in some of those rocks that
accidentally got carried in? Is there anything in some of those very old records ... Anything."

Shells people collected and dropped in middens record the water they grew in, growth band by
growth band (oxygen isotopes; clumped isotopes). OBSERVED in the studies below (ABSTRACT):

| archive | what it gave | study |
|---|---|---|
| method review | shell δ18O gives seasonal climate, season of collection, and global climate change | Leng et al. 2014, *Environmental Archaeology* |
| periwinkle shells, medieval and early-modern Orkney midden | summer water temperature within +0.18 °C of 1992/93-2022; winter overestimated 2-5 °C; modern summers 0.7 °C warmer than the late Little Ice Age | Schöne et al. 2025, *Phil. Trans. R. Soc. B* (theme issue "Shifting seas") |
| clam shells, Tla'amin Nation territory, BC (1065-797 cal BP) | past sea surface temperature and harvest season; species-specific calibration needed | Kuehn et al. 2024, *Palaeo3* |
| mussel shells, Mesolithic middens, Cantabria | early Holocene water temperature from shell δ18O | Milano et al. 2022, *Scientific Reports* |
| database, California Current, 8880 BP to present | 598 shells, 7366 δ18O values from middens, museum and modern shells; usable for warm-cool oscillations and heat waves | Palmer et al. 2022, *Earth System Science Data*; data on PANGAEA, doi:10.1594/PANGAEA.941373 |
| clumped isotopes in shells | most bivalves and gastropods calcify at equilibrium; Δ47 temperatures within ±2.3 °C | Schlidt et al. 2025, *Geochim. Cosmochim. Acta* |

```
also to check (VOID today): fish ear bones (otoliths) in middens; corals carried into sites;
ships' logbooks and other old written sea-temperature records; elder and oral records of sea ice,
fish runs and water warmth (log as instrument readings with channel and conditions).
note: re-using published midden data avoids destroying culturally valued sites (Palmer et al.
2022 make this point). Any new sampling would need the nations whose sites these are.
gap: none of the sources above covers an El Niño-region midden or a deep-past ENSO record. OPEN
```

## Not checked

```
- deep-ocean (below 2000 m) heat: no source read today
- 4billionyearson.org claims (PDO −2.2, weekly +3.4 °C, record warm water volume): verify at NOAA
- CPC Dec 10 discussion read only through a news report
- every ABSTRACT row above beyond its abstract
- the call's statements (tenth record year for ocean heat; NE Pacific heat wave before the event;
  rate faster than the PETM): the first two VOID here; the third is OPEN per Kirtland Turner 2018
```
