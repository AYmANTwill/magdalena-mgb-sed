# Presentation script — MGB-SED Magdalena–Cauca ENSO sediment study

**Deck:** `MGB-SED_Magdalena_deck_projector-ready.pptx` (28 slides). **Target:** ~34 min + discussion.
**How to use:** each slide has a *Say* (what to speak, in natural language), a *Timing*, and a
*Transition* into the next slide. Speak the *Say* in your own words — it is a spine, not a recital.
The one rule: **slide 27 (the guidance question) and the ENSO result (slides 22–25) are where the
time should go — do not let the setup eat them.**

---

## Slide 1 — Title · 0:00 → 0:30
**Say.** "Good morning. This is the MGB-SED modelling of the Magdalena–Cauca basin — a
process-based, distributed sediment model, and the question it answers: does the El Niño–La Niña
cycle change how much suspended sediment the rivers carry, and can a physical model reproduce that?"
**Transition.** "Let me start with the question and why these two specific years."

## Slide 2 — The question, and why these two years · 0:30 → 2:00
**Say.** "The Magdalena is among the world's largest sediment-carrying rivers. ENSO drives strong
year-to-year swings — La Niña is wet here, El Niño dry. The observational link between ENSO and
sediment is documented, but it has never been *reproduced* with a process-based model over the whole
basin. We test it on the wet La Niña of 2011 against the dry El Niño of 2015–16 — the two clearest,
best-observed extremes in our record."
**Transition.** "Before any results, here is exactly where the project stands — honestly."

## Slide 3 — Where we are, honestly · 2:00 → 3:00
**Say.** "Three phases. Model inputs: complete. Hydrology: closed — calibrated and locked at an
input ceiling I'll come back to. Sediment: complete — the calibration ran and the ENSO contrast is
reproduced. One thing to hold onto from the start: the sediment model is driven by *runoff*, not
rainfall directly, so the discharge model is the load-bearing part — that's why most of this talk is
hydrology, and the sediment payoff comes at the end."
**Transition.** "So, what we built — starting with the inputs."

## Slide 4 — Preprocessing pipeline · 3:00 → 4:30
**Say.** "Everything downstream depends on clean inputs. From a conditioned digital elevation model
we derive the river network and 8,672 small sub-catchments — 'minibacias' — each with its own soils,
land cover and slope. Every join was checked; every gap made explicit rather than silently filled."
**Transition.** "Here is that discretisation, and how we verified it."

## Slide 5 — Spatial discretisation and its verification · 4:30 → 6:00
**Say.** "8,672 minibacias on the same index as the forcing. We didn't just trust the delineation —
we verified drainage areas and the routing order against independent references. This matters because
a mis-delineated catchment silently corrupts every flux computed on it."
**Transition.** "A word on method — we did something unusual and deliberate here."

## Slide 6 — Two implementations · 6:00 → 8:30
**Say.** "We implemented the method *twice*, independently. One is fast enough to run a
four-thousand-evaluation calibration; the other carries the full floodplain physics of the source
paper. They agree to within about 0.02 KGE. That agreement is itself a result — it's evidence the
numbers aren't an artefact of one person's code."
**Transition.** "Now the part that makes every later number credible — the model period and the split."

## Slide 7 — Model period and the split · 8:30 → 11:00
**Say.** "Ten years, 2009–2018. We calibrate on neutral years and *hold out* the ENSO extremes
entirely — a Klemeš differential split-sample. No 2011 or 2015–16 observation touches the
calibration. So when the model reproduces the ENSO contrast later, that is genuinely out-of-sample,
not a fit to the answer."
**Transition.** "With that discipline in place — the calibration itself. We made three attempts."

## Slide 8 — Three calibration attempts · 11:00 → 13:30
**Say.** "Each attempt bought something. Attempt one hit the highest raw score but had a recession
nearly three times too slow — physically wrong. Adding a recession term fixed the physics; repairing
the rainfall and switching the evaporation form followed. The adopted fit, H2E, trades a little raw
score for a physically honest model."
**Transition.** "And that trade is the central result of the hydrology."

## Slide 9 — The central result: fixing the physics costs skill · 13:30 → 16:30
**Say.** "This is the honest core. When we forced the recession to be physically correct, the raw
skill score dropped slightly. That is not the model getting worse — it's the model getting *honest*:
the earlier high score came partly from a compensating error. A better-behaved model that scores a
touch lower is the right choice, and we can show exactly why."
**Transition.** "But raw scores across wet and dry years aren't even comparable — here's why."

## Slide 10 — Scoring against a benchmark, not raw NSE · 16:30 → 18:30
**Say.** "You cannot compare a wet-year score to a dry-year score directly — the dry window has far
higher variability, so the same model looks worse there for a reason that has nothing to do with the
model. We score *skill over climatology* instead. And the honest finding: in the dry El Niño phase
our skill over just guessing the average is essentially zero. The model got more honest across
attempts, not better — the dry phase sits at climatology."
**Transition.** "We tested whether repairing the rainfall could move that."

## Slide 11 — Did repairing the rainfall help? · 18:30 → 21:00
**Say.** "A controlled before-and-after. Repairing the rainfall fixed the water *volume* — it cut the
bias almost in half — but it barely moved the *timing* correlation, plus three-thousandths. That
splits the problem cleanly: volume is fixable, timing is not, and timing is what we needed."
**Transition.** "So what does the calibrated model actually produce?"

## Slide 12 — What the calibrated model produces · 21:00 → 22:30
**Say.** "Observed versus simulated discharge at gauges spanning three orders of magnitude in area.
The pattern to notice: the *largest* gauges have the best correlation — up to 0.91 — because they
integrate enough area that rainfall noise averages out. Their remaining error is in amplitude, not
timing." *(Don't ask the room to read the per-panel numbers — speak the pattern.)*
**Transition.** "Now, a data problem we had to solve before any of this was trustworthy."

## Slide 13 — The data defect value screens cannot see · 22:30 → 25:00
**Say.** "Some rain gauges report only on rainy days — the dry days are simply absent from the record.
A screen that checks values can't catch a missing day. We built a neighbour-based detector, inferred
the missing dry days, and the basin rainfall dropped six percent. This is a methodological
contribution in its own right — a defect class that value-based QC cannot detect by construction."
**Transition.** "This kind of check is not a footnote for us — it's how we work."

## Slide 14 — Verification as a first-class activity · 25:00 → 27:00
**Say.** "Mass conservation holds to machine precision. Every join is checked element-wise. We keep a
register of hypotheses we *refuted*. The point: our confidence in a number is proportional to how
hard we tried to break it."
**Transition.** "All of which leads to the finding that closes the hydrology."

## Slide 15 — The model is at its input's ceiling · 27:00 → 30:00
**Say.** "This is the hydrology's scientific contribution. The best correlation this basin allows is
about 0.57 — and we can prove it's the *input*, not the model. The rain-gauge network is too sparse,
and in dry years the rainfall itself can't be reconstructed. This is a *ceiling*, a quantified limit
that transfers to any daily rainfall–runoff model at this gauge density."
**Transition.** "So let me be explicit about what we cannot yet claim."

## Slide 16 — What we cannot yet claim · 30:00 → 31:30
**Say.** "Volunteering limits before you're asked is how you earn trust. We do not publish per-area
sediment yields — our catchment areas disagree too much, so we report absolute flux and ratios only.
Our discharge KGE is 0.16–0.26, below the textbook 0.5 — and slide 15 is exactly *why*."
**Transition.** "Here's what we've resolved since, and the one thing that genuinely remains."

## Slide 17 — What we resolved — and what remains · 31:30 → 33:00
**Say.** "Four things we'd once have listed as next steps are now done: the satellite-rainfall merge
was built and bounded, the evaporation form adopted, the seed test run, and Phase C — the sediment —
completed. The single item that genuinely remains is resolving catchment areas against an external
source, which would unlock per-area reporting."
**Transition.** "Which brings us from water to sediment — the payoff."

## Slide 18 — Phase C: from water to sediment · 33:00 → 34:00
**Say.** "We drove a MUSLE erosion model with the calibrated runoff, after re-deriving the slope
factor to the published method — our original was about four times too strong. The question stays the
same: does the wet/dry ENSO swing change sediment, and by how much? Basin erosion is about
300 million tonnes a year — and I'll only ever quote that as a total, never a per-area yield."
**Transition.** "First, the calibration — and it rails, which is itself the finding."

## Slide 19 — The sediment calibration rails · +
**Say.** "When we tuned the model to the sediment gauges, it railed: it wanted a level knob far below
the physical value, and the best score was near zero. Why is that a *finding*? Because the erosion
equation multiplies seven things the gauge network can't separate — only their product is
identifiable. A nicely fitted coefficient would be hiding the errors, not resolving them. So we
report the level as unresolved, and say exactly why — and two independent implementations agree."
**Transition.** "Now the question we actually care about — set up carefully."

## Slide 20 — The ENSO–sediment question and the physical chain · +
**Say.** "State the hypothesis before the data. The chain is causal: sea-surface temperature shifts
rainfall, rainfall shifts runoff, runoff drives both erosion and transport, and both rise together in
the wet phase. So the wet year *should* carry markedly more sediment. The rest of this section asks:
is it observed, can we reproduce it, and how robust is it?"
**Transition.** "First — what can we even measure?"

## Slide 21 — What is measurable · +
**Say.** "An honest constraint. Sediment flux needs concentration and discharge on the same day at
the same station. Only about half of our station-windows have that — and the single main-stem station
has sediment samples but no discharge in the dry window. So every observed number here is a tributary
result. We say that, rather than implying we cover the whole trunk."
**Transition.** "With that stated — the observed evidence."

## Slide 22 — The observed contrast · +  ·  **let this land**
**Say.** "Every station, two independent estimators, with confidence intervals. Every one shows more
sediment in La Niña than El Niño — 22 of 22 ratios above one, no counter-examples. The magnitude is
honestly a range: about three to five times in the primary windows, five to nine in the sharper
windows. Quoting a single number would be false precision; the honest statement is a factor of three
to nine."
**Transition.** "Now — how can a model with a weak calibration test this at all?"

## Slide 23 — Why a weak calibration can still test the contrast · +
**Say.** "This is the key idea. Sediment equals a level knob times a slope factor times a
runoff term — and the wet/dry *ratio* cancels the level knob and the slope factor exactly, because
they're the same every day. So the contrast is immune to the thing we couldn't pin down. A model too
weak for absolute daily tonnage is still a valid instrument for the relative ENSO signal."
**Transition.** "So here is the model's answer."

## Slide 24 — The modelled contrast · +  ·  **THE RESULT**
**Say.** "The model reproduces it — 18 of 18 stations show La Niña greater than El Niño, with a median
of about three times, matching the observations, and with *no* tuning of the level knob to get there.
This is the study's positive result: the contrast is captured even though the absolute level isn't
identifiable."
**Transition.** "And it isn't an artefact of a choice we made."

## Slide 25 — Robustness · +
**Say.** "We varied the storm exponent and the window definition — six combinations. The direction
holds in every single one, 18 of 18 each time. The magnitude moves, honestly, but never the sign —
and the sharper windows give the larger contrast, exactly as the observations do."
**Transition.** "Now the limits — measured, not waved away."

## Slide 26 — The limits, quantified · +
**Say.** "Three limits, each a number. Only about 18 usable gauges — a physical limit of the network,
not a processing gap. The rainfall ceiling can't be lifted — at best plus six-thousandths. And the
absolute level is non-identifiable. The conclusion survives all three because it's a ratio — which is
exactly why we report the ratio as the result and the tonnage as honestly open."
**Transition.** "Which brings me to the question I'd most value your guidance on."

## Slide 27 — The question for you · +  ·  **THEN STOP AND DISCUSS**
**Say.** "Given all this — is a rigorously-measured input ceiling, plus a reproduced ENSO contrast, an
acceptable closing statement for this work? Or do you expect conventional adequacy on the absolute
daily flux — in which case we'd need denser rainfall than IDEAM provides, or a reduced target? This is
the most useful thing we can settle today." *(Stop. Let the discussion happen.)*

## Slide 28 — What we contributed *(backup / summary if asked)*
**Say.** "In one breath: the ENSO sediment contrast reproduced out-of-sample, 18 of 18; a proof that
the absolute level is not identifiable from this network; two independent implementations that agree;
a quantified input ceiling that transfers beyond this basin; and a QC methodology including a defect
class value-screens cannot see."

---

### Anticipated hard questions
- *"Your KGE is low."* → "For daily suspended sediment it's expected — the no-skill line is −0.41,
  and the ceiling is the r ≈ 0.57 rainfall, which we proved can't be lifted. The contrast is the
  result, and it's a ratio, immune to that."
- *"Why not just get better rainfall?"* → "We tried — the satellite merge was built and bounded at
  +0.006 r. There is no denser gauge network. It's a data limit, not a processing gap."
- *"Isn't a railed fit a failure?"* → "It's a diagnosis. The pre-registration commits to a negative
  result being publishable, and non-identifiability is a real finding, not an embarrassment."
