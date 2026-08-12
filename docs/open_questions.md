# Open questions (decisions to lock with the advisor)

> **STATUS — SUPERSEDED; all three questions are resolved.** Q1 (mainstem sediment) → [docs/19](19_sediment_qc_audit.md) and [docs/32 §R6](32_ssc_qc_audit.md): one Magdalena-trunk SSC station exists (`21237020`). Q2 (study years) → [docs/07](07_enso_years.md), re-decided explicitly in [docs/30 §1](30_phase_c_plan.md): **2011 vs 2015–16, kept**. Q3 (basin extent) → [docs/15](15_domain_correction.md): whole basin, 8,672 minibacias. The project's current open registers are listed in [docs/00_INDEX.md](00_INDEX.md) §4.

These three decisions gate the project. Until resolved, downstream work carries risk.

## Q1 — IDEAM sediment stations on the Magdalena (HIGHEST RISK)

**Question:** Which suspended-sediment stations exist on the Magdalena, where, and for which periods?
**Why it matters:** Without sediment calibration data, the sediment model cannot be calibrated — **no data, no project.**
**Action:** Search the **DHIME** portal (`https://atencionciudadano.ideam.gov.co/`) for sediment stations; check
record length and overlap with the candidate ENSO years.
**Update (2026-07-27):** literature scan confirms an extensive IDEAM suspended-sediment network (30–40+ sites), with
**Calamar** (downstream reference, ~10.25° N, records to ~2010) and **Puerto Berrío** (mid-basin, codes 23095010 /
23090110) as key gauges; data are free on DHIME. See `06_ideam_stations.md`. Risk downgraded red → amber/green.
**Remaining check:** confirm suspended-sediment coverage for **2011** and **2015–2017** directly on DHIME (sediment is
sampled less often than discharge).
**Update (2026-07-28) — DHIME investigated (pivotal):** **Calamar [29037020]** is on the Magdalena but Limnimétrica —
discharge only, **no suspended-sediment series**. **No lower-Magdalena mainstem station** has sediment covering both
2011 and 2015–2016. Rich sediment records covering both years exist only on the **Sierra Nevada / Ciénaga Grande de
Santa Marta rivers** (Fundación [29067120] 2002–2026; Puente Ferrocarril/Aracataca [29067130] 1984–2025) — not the
Magdalena. See `progress_journal.md` for Paths A/B/C.
**Update (2026-07-28) — self-service routes exhausted:** verified that the **Magdalena mainstem** suspended-sediment
data is not publicly obtainable — DHIME exposes sediment only for **tributary** stations (Sogamoso/Lebrija, Cauca/Nechí,
Cesar, Ciénaga Grande; several run to 2018), not the mainstem (Calamar, Puerto Berrío, Barrancabermeja, El Banco =
discharge only). datos.gov.co has no IDEAM suspended-sediment measurement dataset (only "Muestreo Geoquímico Sedimentos",
unrelated). No geoservice/WFS serves time series. The literature's Calamar sediment (1975–2010) therefore requires a
**formal data request to IDEAM** (or the advisor's own data).
**Status:** ~~ESCALATED TO ADVISOR — memo drafted requesting mainstem sediment data + confirming years (2011 vs 2015–2016)
and region. Decision (Path A vs B) depends on his answer.~~
> ✅ **RESOLVED — no advisor action is pending. Stamped 2026-08-12.** The escalation was overtaken
> twice. (1) A colleague retrieved IDEAM sediment as the variable **CM** ([docs/12](12_sediment_data_status.md)):
> *"we now have observed daily sediment concentration in **both study years**, across several
> sub-basins, at tributary stations."* (2) Stage C1 then measured the network end to end —
> [docs/32](32_ssc_qc_audit.md) §R6: **79/79 stations classified, each with a deciding
> measurement**; 28 mapped to minibacias; **6 usable + 12 usable-with-caveat = 18**. The mainstem
> limitation is real but is now quantified rather than blocking: *"`21237020` ARRANCAPLUMAS
> (Magdalena — **the only Magdalena-trunk SSC station in the entire network**) … This is the
> quantitative form of 'Phase C is blocked on mainstem SSC'."* The path question was settled by
> the team, not the advisor: [docs/30](30_phase_c_plan.md) §1 — *"The advisor was asked the Phase B
> scope question … and **declined to answer** — told the team to decide."*

## Q2 — Confirm the study years

**Question:** La Niña **2011** vs El Niño **2015–2016** or **2017**?
**Why it matters:** Determines forcing periods and the availability window of observed discharge/sediment data.
**Constraint:** The chosen El Niño year must have adequate IDEAM coverage (ties to Q1).
**Update (2026-07-27):** ONI classification (see `07_enso_years.md`): 2010–2011 = **strong La Niña**;
2015–2016 = **very strong El Niño**; **2017 = weak La Niña / neutral, NOT El Niño**. Recommend
**La Niña 2011 vs El Niño 2015–2016** (drop 2017). Cleanest strong opposite-phase contrast in the recent record.
**Status:** ~~RECOMMENDATION READY — 2011 vs 2015–2016, to approve with the advisor.~~
> ✅ **DECIDED — no advisor approval is pending. Stamped 2026-08-12.** The recommendation was
> adopted by team decision, and re-decided explicitly under the Phase C plan:
> [docs/30](30_phase_c_plan.md) §1 — *"**Decision: keep 2011 (La Niña) vs 2015–16 (El Niño).**"*
> The ONI grounds are [docs/07](07_enso_years.md), which also settles the placeholder: *"**2017 is
> NOT an El Niño year**; it was weak La Niña/neutral."* The observed contrast this pairing
> produces is measured in [docs/34](34_observed_enso_contrast.md).

## Q3 — Whole basin or sub-basin?

**Question:** Model the entire Magdalena, or a sub-basin?
**Why it matters:** The full Magdalena at 30 m exceeds IPH-HydroTools' **~250 M cell** limit
(~257,000 km² → ~285 M cells; the 30 m ceiling is ~225,000 km²).
**Options:** (a) sub-basin at 30 m; (b) whole basin at coarser resolution; (c) whole basin tiled.
**Working decision (2026-07-27):** target = **whole Magdalena** (as stated by the advisor: "el río Magdalena");
build and validate the full MGB-SA workflow on a **substantial Andean pilot** first — upper + middle Magdalena down
to a mid-basin gauge (~Puerto Berrío / Barrancabermeja), ~80,000–110,000 km², at full 30 m (well under the limit) —
then scale to the whole basin (coarser resolution or tiling). Exact pilot outlet to be fixed when the calibration
gauge is chosen from IDEAM. **To confirm with the advisor.**
**Status:** ~~DECISION PROPOSED — pilot-first at 30 m; full-basin scaling method still to confirm.~~
> ✅ **DECIDED AND BUILT — no confirmation is pending. Stamped 2026-08-12.** The pilot-first route
> was not taken: the whole basin was built directly at **90 m**. The locked domain is
> [docs/15](15_domain_correction.md) (east edge −72.9 → −72.3), and the delivered model is
> **8,672 minibacias over 257,097 km²** — the figure Phase A closed on (docs/CONVENTIONS.md "Phase status")
> and that every downstream doc uses.

## Framing for the EMINES defense

- **Research component** (evaluated by UMNG via the report): the modelling + comparison above.
- **Human-experience component**: a focused Colombia/Morocco comparison on a specific dimension (to define).
