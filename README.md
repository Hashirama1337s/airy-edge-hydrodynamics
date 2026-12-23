# The Airy edge: where the fluid picture of a black-hole plasma stops working

**The fluid picture of a black-hole plasma stops working at a point that, followed from 3 to 32768 dimensions, creeps towards a fixed spot as one over the cube root of the dimension, with an Airy-function coefficient (formal result, no error bounds).**

![Where the fluid ends: Some hot plasmas behave like a fluid. We followed where that picture fails. 3 to 32,768, dimensions followed (no error bounds).](brand/header.svg)

[![DOI 10.5281/zenodo.23942230](brand/doi.svg)](https://doi.org/10.5281/zenodo.23942230) ![Licence: text and data CC BY 4.0, code MIT](brand/licence.svg) [![Moki & Julio lab map](brand/lab.svg)](https://github.com/Hashirama1337s)

Moki & Julio · 2026 · version 1.0.1

**Read** [paper.md](paper.md) · **PDF** [paper.pdf](paper.pdf) · **Re-run** [REPRODUCE.md](REPRODUCE.md) (Python + mpmath, seconds to minutes) · **Check**
[SEALS/HASHES.md](SEALS/HASHES.md) · **Companion** [Paper I](https://github.com/Hashirama1337s/large-d-gregory-laflamme)

## In plain words

**The question.** Physicists model some hot plasmas with a black hole in one extra dimension. Stir the plasma gently and it flows like a fluid, described by an endless series of corrections. How far can that series be trusted, and what happens as the number of dimensions goes up?

**The analogy.** Picture a goat tied to a stake. The rope must stop short of the nearest bramble bush in any direction, so the goat grazes a circle. The series is the goat, and the bush is a trouble spot off to the side of the real path. Find the bush, and you know how far the series reaches.

**The surprise.** The bush is a collision, where a slow ripple of the fluid meets a faster-dying one. Others located it in 2019 and 2022, for 4 and then 3 dimensions. Followed to many dimensions, it creeps towards a fixed spot, already known from work in 2023. What we add is the schedule, set by the Airy function, a classic wave shape.

**What nobody knew.** As far as our dated search found, nobody had published this point above 4 dimensions.

**Where we are.** We followed it from 3 to 32,768 dimensions. The law is derived, not fitted, but it has no error bounds, so nothing here is proved. Several sealed tests failed, one was void, and all are listed. Not yet reviewed by a human expert.

**Why it matters.** It gives a simple formula for how far the fluid picture is likely to reach when there are many dimensions.

**Magic-trick line.** At 32,768 dimensions the computed distance to the fixed spot is 0.1720. The law, with nothing fitted, says 0.1718.

**Ceiling line.** One kind of flow in one setting. That our bush is the nearest one was checked only at a few dimensions.

<details>
<summary><b>The longer story: credits, exact numbers and every miss</b></summary>

**The question.** Holography models a hot plasma with a black hole in one extra dimension (here a "black brane", a
black hole stretched flat into a sheet, in anti-de Sitter space, a curved space-time that acts like a box). Stir the
plasma gently and it flows like a fluid. Physicists write that flow as a series, one term per power of the wavenumber
(how tightly packed the ripples are). How far can that series be trusted, and where does that limit go as the number
of dimensions d is turned up?

**The analogy.** A goat tethered to a stake. The rope must stop short of the nearest bramble bush in any direction, or
the goat gets tangled, so it grazes a circle; a bush off to the side of the path still limits how far along the path it
gets. The series is the goat, zero wavenumber the stake, and the bush a trouble spot at a *complex* wavenumber (a + bi,
where i times i is -1), off the line of real wavenumbers. Where the picture breaks: "the circle ends at the nearest
trouble spot" is a theorem about series, not rope, and we checked that our bush is the nearest one only at a few
dimensions.

**The surprise.** The bush is a collision: a point where the slow fluid ripple meets a faster-dying one. Grozdanov,
Kovtun, Starinets and Tadić showed this in 2019 and located it for our 3 + 1 dimensional world (d = 4); d = 3 followed
in 2022. Followed to large d, the collision point creeps towards a fixed spot as one over the cube root of d, with a
coefficient from the first complex zero of a combination of **Airy functions** (the classic wave shape at a turning
point). The Airy pattern itself was known at large dimension (Emparan, Suzuki and Tanabe 2014; Casalderrey-Solana,
Herzog and Meiring 2018, at zero wavenumber), and the fixed spot was found in earlier work (2023).

**What nobody knew.** The number of dimensions d is a dial, and turning it up makes the equations simpler. As far as
our dated search found (INSPIRE, arXiv and Zenodo, to 17 November 2026), nobody had published this collision point at
any d above 4.

**Where we are.** We followed the collision point, c0, from d = 3 to d = 32768. The Airy law was derived without
fitting but with no error bounds, so nothing here is proved. Predictions and pass bars were sealed (hashed) before the
answers were read. A no-fit model built from the same derivation predicted c0 at d = 8192, 16384 and 32768 to
8.1e-6, 2.6e-6 and 8.2e-7, but that test was not strictly blind: the model's form was shaped while watching d up to
4096, and the computed answers were already on disk. A numerical census places the reach of the series within a thin
band just below |c0| at d = 512, 1024 and 8192 (one solver family). Below the edge, re-summed series matched separately
computed ripples in 17 of 17 and 16 of 16 sealed cells at d = 3 to 6. The misses stay on the record: several sealed
tests FAILED (DYN1 P1 and P2, DYN1b P5, THEORY T4 as sealed, RC2, and RC3 P2 under the nearest-pair reading), the
radius repair test RC3R was VOID, and SHEAR C1 printed FAILED/INCOMPLETE because of a scorer key bug. Checked by a
separately briefed referee seat of the same lab, not peer reviewed; full limits below.

**Why it matters.** It suggests how far the fluid picture of such a plasma reaches at large d, and gives a simple
large-d formula (formal, no error bounds) for a point computed before only at d = 3 and 4.

**Magic-trick line.** Turn the dimension dial up to 32768 and the edge of the fluid picture walks towards a fixed spot
on a schedule written by the Airy function: there the computed distance is 0.1720, and the law alone, with nothing
fitted, gives 0.1718.

**Ceiling line.** One channel (shear, sideways flow), one background, a formal law with no error bounds, and the
nearest-trouble-spot check made only at a few dimensions; the sound channel and the further rungs of the Airy ladder
are open.

</details>

If you want to build on this, run `python code/airy_constants.py` (mpmath, about 2 seconds): it prints the Airy
constants and how far the leading law misses the computed points at d = 8192, 16384 and 32768.

![The trouble spot c0 in the plane of complex wavenumber squared, tracked from d = 3 to d = 32768: it arcs over the top of the plane and settles towards the fixed spot -2, where a zoom shows it following the Airy law](figures/c0-track.svg)

*The trouble spot c0 (the collision point that limits the fluid series wherever a full search was made) in the plane of complex wavenumber squared, followed continuously from d = 3 to d = 32768. The line joins the computed points; it is a tracked continuation, checked by a full search for trouble spots only at d = 4 (by others), 256, 512, 1024 and 8192. As d grows, c0 creeps towards the fixed spot qfr^2 = -2 (white ring), which was known before. The zoom shows the end of the track with the leading Airy law -2 + A d^(-1/3) (blue), derived without fitting by an approximation method that gives no error bounds, and drawn for d >= 256; the law is a large-d statement and is not meant to work at small d.*

## At a glance

*The exact claims, for specialists. Terms are explained in "How it works" and "Words you will meet".*

- **Law.** For the shear channel of the planar AdS_{d+1} Schwarzschild black brane, the level-crossing critical point c0
  approaches (qfr^2, wfr) = (-2, i) as d^(-1/3), with A = -4 T1 2^(-1/3), B = 2i T1 2^(-1/3), T1 = Ai'(U1)/Ai(U1); no
  d^(-2/3) term; (qfr^2 + 2) - 2i(wfr - i) = 4/d + O(d^(-4/3)). Formal matched asymptotics, no remainder bound.
- **Forward test (BAR-THEORY), with its hedge.** Parameter-free model A predicted c0 at d = 8192, 16384, 32768 to
  8.1e-6, 2.6e-6, 8.2e-7 in qfr^2. This was not a blind test in the strict sense: the model's form was shaped while
  watching d <= 4096, and the computed answers were already on disk when the predictions were written. The test rests on
  the theory seat's word that it did not look.
- **Radius.** A numerical monodromy census places the radius of convergence in [|c0| - dr, |c0|] at d = 512, 1024 and
  8192 (dr = 0.005, 0.005, 0.002), barring a pole or a cancelling branch-point pair within one sector; one solver family.
  A second solver family, with exponent and fit model supplied in advance, is consistent with radius = |c0| at
  d = 2048 only; at d = 8192 it does not confirm it, and the
  repair test was VOID.
- **Below the edge.** Pade-resummed 1/d series agree with separately computed shear diffusion poles (17 of 17 sealed
  cells, 16 fresh) and sound poles (16 of 16, one a control) at d = 3..6, within sealed bars.
- **Pole skipping.** (-2, i) is also the d -> infinity limit of the published sound-channel pole-skipping point, which
  approaches it as 1/d, not d^(-1/3). We flag the coincidence as an open question, not a link.

Full wording, prior art (GKST19a/b, GL22, CHM18, EST14, GLP23 and others) and disclosures: [paper.md](paper.md). The
scorecard:

![Scorecard of every sealed test](scorecard.svg)

Full technical record: [TECHNICAL.md](TECHNICAL.md).

## What we do not claim

- The Airy law comes from formal matched asymptotics with no error bounds. The input N1_t = -zeta(3) of model A is
  numerically identified. "On the hydro sheet" depends on the path convention (radial continuation from q2 ~ 0).
- The forward-test accuracy (8e-6 down to 8e-7) belongs to the full model A, which was shaped on d <= 4096. The computed
  answers were already on disk, so independence rests on the theory seat's self-report.
- The radius statement holds only at the listed d: monodromy at 512, 1024 and 8192 (blind to a thin band below |c0|, to
  poles and to cancelling branch-point pairs inside one sector; one solver family; scorer written after the data); the
  coefficient route is consistent at 2048 only; at 8192 it does not confirm, and the repair test was VOID.
- The radius is that of the series for the ripple frequency wfr(q2), not of the fluid's constitutive relations (how
  fluxes depend on densities); the two can differ.
- Whether c0 is the nearest trouble spot for every 4 < d < 512 is open (checked at d = 4 by others and at d = 256 here).
- One channel (shear) and one background (the neutral planar brane). Below the edge: agreement within sealed bars, not
  exactness, and the Pade convergence is not proved.
- Several sealed tests FAILED (BAR-DYN1 P1, P2; BAR-DYN1b P5; BAR-THEORY T4 as sealed; BAR-RC2 P1, P2; BAR-RC3 P2 under
  the nearest-pair reading) and one is VOID (BAR-RC3R). BAR-SHEAR C1 printed FAILED/INCOMPLETE (scorer key bug).
- The internal referee is a separately briefed seat of the same lab, not external peer review.

## How it works

### The idea

A series around zero works inside a circle whose edge is set by the nearest trouble spot. Find the trouble spot and you
know how far the fluid series for the ripple frequency can be pushed.

![At d = 8192 the fluid series works inside a circle around zero whose edge is set by c0 and its mirror image, which sit off the real line of wavenumbers; the green circle through them has radius 1.9668, and a numerical census places the radius between 1.9648 and 1.9668](figures/circle-of-trust-d8192.svg)

*At d = 8192. The fluid series is a series in qfr^2 around zero, so it works inside a circle whose edge is set by the nearest trouble spot. The green circle passes through c0 and its mirror image (orange crosses), where two ripples of the plasma collide; its radius is |c0| = 1.9668. Neither cross lies on the blue line of real wavenumbers, yet they limit the series there too. A numerical census of the whole disc (one solver family) places the radius between 1.9648 and 1.9668, barring a pole or a cancelling pair of trouble spots inside one sector; the upper end assumes the trouble spot the census found is c0 itself. Such a census exists only at d = 512, 1024 and 8192.*

```mermaid
flowchart LR
  A[Plasma ripples<br/>fluid series in the wavenumber] --> B[Series works only inside<br/>a circle around zero]
  B --> C[Edge = collision point c0<br/>slow ripple meets a fast one]
  C --> D[Followed c0 from<br/>d = 3 to d = 32768]
  D --> E[c0 creeps to a fixed spot<br/>as d to the power -1/3]
  E --> F[Coefficient from the first<br/>zero of Ai'^2 - U Ai^2]
```

The fixed spot, written in thermal units as (qfr^2, wfr) = (-2, i), was not new: earlier work (2023) found qfr^2 = -2
as the singularity of a partially summed series at large d. What is new is how c0 approaches it, and the coefficient.

### A worked example

Measure the wavenumber q and the frequency omega in units of the plasma temperature: qfr = q/(2 pi T) and
wfr = omega/(2 pi T). Write q2 = qfr^2. The fluid series is a series in q2 about q2 = 0, and it works for |q2| < |c0|,
if c0 is the nearest trouble spot.

A textbook example of the same effect (not from this repo): the series for 1/(1 + x^2) is 1 - x^2 + x^4 - ... It stops
working at |x| = 1, although the function is smooth on the whole real line, because it blows up at the complex points
x = i and x = -i.

The law says that, as d grows,

    qfr_c^2 + 2 = A d^(-1/3) + ...,    wfr_c - i = B d^(-1/3) + ...,
    A = 1.021165 + 5.400669i,         B = 2.700334 - 0.510583i.

A and B come from U1 = -2.790298 + 1.094310i, the first zero (with positive imaginary part) of W(U) = Ai'(U)^2 - U Ai(U)^2,
where Ai' is the slope of Ai. The Airy function Ai is the classic solution of y'' = U y; it appears wherever a wave meets a turning point.

![Log-log plot of the distance from c0 to the fixed spot -2 against d: from d = 256 on, the computed track and the Airy law with slope -1/3 lie almost on top of each other](figures/c0-approach-rate.svg)

*How far c0 is from the fixed spot qfr^2 = -2, against the number of dimensions d (both axes on log scales). The green line joins the computed points of the track. The blue dashed line is the leading Airy law, distance = |A| d^(-1/3) with |A| = 5.4964 from the first complex zero of Ai'^2 - U Ai^2; nothing in it was fitted to the track (formal matched asymptotics, no error bound proved). It is drawn only for d >= 256 because it is a large-d formula. At d = 32768 the computed distance is 0.1720 and the law alone gives 0.1718.*

A worked example at d = 8192. The numerically computed critical point is c0 = -1.948369 + 0.268858i, so |c0| = 1.96683:
the fluid series in q2 reaches about that far. The leading law alone, -2 + A/8192^(1/3), misses it by 0.0014. A fuller
model built from the same derivation (model A, which adds the first 1/d correction and has no fitted parameters) misses
by 8.1e-6 (form shaped on d <= 4096, answers already on disk; see "At a glance"). The accuracy belongs to that full model, not
to the leading Airy term.

Where do the numbers come from? The c0 values are numerical: a separate seat solved the equations and refined them at
150 bits, and a deposit script (`code/table4.py`) re-checks them at 110 bits. The law and model A are analytic, except
that one input of model A, a slope equal to minus zeta(3) = -(1 + 1/8 + 1/27 + ...), was identified numerically.

## Reproduce and reuse

Questions this lets you answer:

- Where is the shear critical point of the AdS_{d+1} black brane at large d, and so how far does its fluid series reach?
- What are the Airy constants U1, T1, A, B to 30 digits?
- Do the sealed predictions, verdicts and hashes check out?

**Re-run the headline numbers** (Python 3 with mpmath, numpy and gmpy2; run from the top folder). `-c core.autocrlf=false`
keeps the files byte for byte as committed; on Windows a default clone converts line endings and every line of the hash
check then fails.

```
git clone -c core.autocrlf=false https://github.com/Hashirama1337s/airy-edge-hydrodynamics
cd airy-edge-hydrodynamics
mkdir out
python code/airy_constants.py
python code/inner.py
python code/ntaylor.py
python code/ntaylor_hi.py
python code/critmodel.py bessel2 256 512 1024 2048 4096
python code/asym.py
python code/predict_THEORY.py
python code/verdict_THEORY_amended.py
sha256sum -c MANIFEST.sha256
```

`code/airy_constants.py` should end with

```
d =  8192  leading-law miss |q2 + 2 - A d^(-1/3)| = 0.0013615
d = 16384  leading-law miss |q2 + 2 - A d^(-1/3)| = 0.00067005
d = 32768  leading-law miss |q2 + 2 - A d^(-1/3)| = 0.00033089
```

and `code/verdict_THEORY_amended.py` with

```
{'T1': 'HOLDS', 'T2': 'HOLDS', 'T3': 'HOLDS', 'T4': 'FAILED', 'T4prime': 'HOLDS', 'T5': 'HOLDS'}
```

`out/PRED-THEORY.json` comes out byte-identical to the sealed prediction file `data/theory/PRED-THEORY.json`. Every
expected output, the d = 4 control (`code/table4.py`, about 1.5 min) and the longer census runs are in
[REPRODUCE.md](REPRODUCE.md). `MANIFEST.sha256` on the main branch covers the files as they are now, including this
README. To check the archived release (the Zenodo v1.0 deposit) instead, run `git checkout v1.0` right after `cd`, then
the same commands.

**Reuse the leading law at your own d.** This is the recipe of `code/airy_constants.py`, trimmed to a function:

```python
import mpmath as mp
mp.mp.dps = 30
W = lambda U: mp.airyai(U, 1)**2 - U * mp.airyai(U)**2      # Ai'^2 - U Ai^2
U1 = mp.findroot(W, mp.mpc(-2.79, 1.094))                    # first zero with Im U > 0
T1 = mp.airyai(U1, 1) / mp.airyai(U1)
c = mp.mpf(2) ** (-mp.mpf(1) / 3)
A, B = -4 * T1 * c, 2j * T1 * c

def edge(d):
    """Leading Airy law: (qfr^2, wfr) of the shear critical point c0 at dimension d (no 1/d terms)."""
    s = mp.mpf(d) ** (-mp.mpf(1) / 3)
    return -2 + A * s, 1j + B * s

q2, w = edge(8192)
print(mp.nstr(q2, 8), mp.nstr(w, 8))   # (-1.9493438 + 0.26790711j) (0.13395355 + 0.9746719j)
```

Compare with the computed c0(8192) = -1.94836923521368989578 + 0.26885790575211286270i: the miss is 0.0013615, as above.
For far better accuracy use model A: its values at d = 2^8 .. 2^27 are in `data/theory/asym.json` (key `model`). The law
is a large-d statement; at small d it is not accurate.

## Words you will meet

- **Holography / AdS black brane** - a black hole with a flat (planar) horizon in anti-de Sitter space, used as a model of
  a hot plasma; d is the number of dimensions of the plasma side.
- **Hydrodynamics (fluid series)** - the description of slow, long ripples as a fluid, written as a series in the
  wavenumber squared.
- **Radius of convergence** - how far from zero a series keeps working; set by the nearest trouble spot.
- **Critical point (c0)** - a complex wavenumber where two ripple frequencies of the plasma collide.
- **Complex number** - a number a + bi with i times i = -1; here wavenumbers and frequencies are allowed to be complex.
- **Airy function** - the classic solution of y'' = U y, found wherever a wave meets a turning point.
- **Matched asymptotics** - solving an equation separately in zones and stitching the pieces together; "formal" means
  without a proof of how big the leftover is.
- **Monodromy census** - walking the fluid solution around closed loops in the complex plane to detect trouble spots.
- **Pole skipping** - special points where a plasma response is ambiguous; known from earlier work.
- **Sealed test / seat** - predictions hashed before the answer is read; a seat is one separately briefed computation.

## Open doors

What this work leaves open, and what we noticed along the way but did not follow up, for anyone who wants to take the next step.

- **Is c0 the edge at every dimension between 4 and 512?** The fluid series stops at the nearest trouble spot. That c0 is the
  nearest one was checked at d = 4 (by others) and at d = 256 (by a census here), and the radius was checked numerically at
  d = 512, 1024 and 8192; in between we only followed c0 continuously, which cannot rule out another trouble spot coming
  closer. *Status:* open as far as our dated search found (17 November 2026; INSPIRE, arXiv and Zenodo: no published shear
  critical point at any d > 4 and no large-d census of the nearest one). *Start here:* the track `data/DYN1/track_c0.jsonl`,
  the census `data/DYN1/census_256.json`, and the census code `code/sector.py` and `code/rc.py`. *Ceiling:* the radius of
  the fluid series settled at every d from 4 up.
- **The other rungs of the ladder.** The further complex zeros of Ai'^2 - U Ai^2 (U2 = -4.457445 + 1.026505i, U3 =
  -5.846242 + 0.979174i, ...) predict a whole ladder of further critical points behind c0, and the census at d = 256 found 24
  critical points with |q2| < 3. Whether each rung follows the d^(-1/3) law with its own zero was not checked. *Status:*
  UNTESTED observation from this work. *Start here:* Section 3.2 of [paper.md](paper.md), `data/DYN1/census_256.json` and
  `code/airy_constants.py`. *Ceiling:* one formula for the whole ladder of critical points at large d.
- **An Airy law for sound?** We studied one channel, shear (sideways flow). For the sound channel (pressure waves) an
  analogue of the law has been derived, but it is not part of this release and its forward test could not yet be
  evaluated. *Status:* open as far as our dated search found (17 November 2026; INSPIRE, arXiv and Zenodo: no large-d law
  for the sound-channel critical point). *Start here:* Appendix B.2 of [paper.md](paper.md) and the sound-pole predictions
  and blind values in `data/DYN3/`. *Ceiling:* a tested large-d law for the sound edge, and with it the reach of the sound
  fluid series.
- **Why the two special points meet.** As d grows, c0 and the published sound-channel pole-skipping point (a special point
  where a plasma response becomes ambiguous) head to the same spot (-2, i), at different rates (d^(-1/3) against 1/d). At
  d = 3 and 4, earlier studies found that pole skipping is not directly related to the radius of convergence. *Status:*
  open as far as our dated search found (17 November 2026; INSPIRE, arXiv and Zenodo: no statement that the two points
  merge at large d). *Start here:* Section 7 and Table 4 of [paper.md](paper.md), and `code/airy_constants.py`.
  *Ceiling:* a mechanism that links the two points at large d, or a clean argument that the meeting is a coincidence.
- **Derive the -zeta(3) slope and bound the error.** The law comes from matched asymptotics (stitching solutions from
  separate zones) without error bounds, and one input of the full model, a slope equal to -zeta(3), was identified
  numerically rather than derived. *Status:* UNTESTED observation from this work. *Start here:* Sections 3.2-3.4 of
  [paper.md](paper.md), `code/inner.py`, `code/ntaylor.py`, `code/ntaylor_hi.py`, `code/asym.py` and `data/theory/`.
  *Ceiling:* the Airy law as a theorem with an explicit bound on what it leaves out.
- **Meeting the exact fixed-d methods.** A 2026 study computes shear transport coefficients at fixed d with multiple
  polylogarithms (a family of special functions) and writes that the simplification of the large-d expansion is not
  visible in that description, so how it emerges "remains to be understood". *Status:* open according to Arnaudo 2026
  (arXiv:2602.06120, Section IV; no later answer found in our search of 17 November 2026). *Start here:* the exact
  large-d shear coefficients in Appendix C of [paper.md](paper.md) and the law of Section 3. *Ceiling:* one description of
  the shear channel in which both the exact fixed-d structure and the large-d Airy behaviour can be seen.

## How to cite

```
Moki & Julio (2026). The Airy edge of shear hydrodynamics: a large-d law for the critical point of the AdS_{d+1} black brane, with a numerical radius bound at d = 512, 1024 and 8192. Version 1.0.1. Zenodo. https://doi.org/10.5281/zenodo.23942230
```

The DOI always resolves to the newest archived version. Version 1.0.1 is 10.5281/zenodo.24318318; version 1.0 is 10.5281/zenodo.23942231. Machine-readable: [CITATION.cff](CITATION.cff).
LICENSE (CC BY 4.0, everything except code/), LICENSE-CODE (MIT, code/).

v1.0.1: adds Open doors and figures; no change to the certified results.

## Related projects

- [large-d-gregory-laflamme](https://github.com/Hashirama1337s/large-d-gregory-laflamme): the Gregory-Laflamme threshold of a black string as an exact large-dimension series
- [certified-chen-lebrun-weber](https://github.com/Hashirama1337s/certified-chen-lebrun-weber): a certified computed approximation of the Chen-LeBrun-Weber Einstein metric
- All projects: [the Moki & Julio lab map](https://github.com/Hashirama1337s)

---

*Prepared with AI assistance; what was checked, and by what, is stated above.*
