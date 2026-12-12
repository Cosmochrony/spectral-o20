This repository contains the source of the **O20** Cosmochrony paper  
*Projective Persistence and the Physical Sub-Spectrum:
A Dynamical Selection Criterion for the Capacity Exponent*.

This work extends the **spectral admissibility sub-programme** by addressing
the next structural issue left open by **O19**:

> Given a supplied observable, threshold and power law, which exponent interval corresponds to
> a crossing within a specified cascade window?

**Version 1.18.** The historical value $\delta_{\mathrm{pair}}\approx7.44$ is no longer attributed to O16,
which asserts no numerical exponent. O19 1.3 withdraws its claim to construct a pipeline-independent canonical
observable: its own residual factor is trivial ($r\equiv1$, Lemma 2.4) and its former Proposition 7.2 is now Open
Problem 7.2. O20 uses the O19 canonical observable as a proposed, case-dependent observable, not as a
constructed convention-free one. The values $r(c,q)\in\{1,2,3,4\}$ are a historical hypothesis; on the
real O12/O13 pipeline O16's conjugate-block identity forces $r\equiv1$ within its contract, and O17's
normalisation statement is internal to its toy model.

**Version 1.17.** The former physical interpretation of $[7.4,10.6]$ is withdrawn.
O6 proves only $\beta_{\mathrm{eff}}\leq1/(\alpha+1/2)$ under its effective growth hypothesis
(G_R) and a power-law redundancy Ansatz in the exploration variable $p$.
Its countermodel $\alpha=8$, $p=n^{1/17}$ satisfies those premises but refutes equality.
The reciprocal is retained only as a defined legacy diagnostic; the historical range $[7.4,10.6]$
is neither a necessary nor a sufficient condition selecting the charged-lepton cascade window.

# Context

**O19** proposes:

- a case-dependent **canonical pair-level** observable
  \[
  \sigma_{\mathrm{pair}}^{\mathrm{can}}(n)
  \]
  intended to remove a residual amplitude ambiguity of the O12/O13 Gram–Schmidt pipeline;
  its own residual factor is trivial ($r\equiv1$, O19 Lemma 2.4) and its pipeline independence is not established
- that a constant normalisation factor leaves the exponent \(\delta_{\mathrm{pair}}\) unchanged

The historical comparison value \(\delta_{\mathrm{pair}} \approx 7.44\) is not asserted by O16.

The normalisation problem therefore remains open:

- the observable class is motivated by **O16–O18** (its fibre reading is an open bridge)
- the amplitude normalisation is the open proposal of **O19**
- the threshold-crossing template must determine its own symbolic interval;
  it supplies no physical restriction to the historical range $[7.4,10.6]$

This defines the scope of **O20**.

# Core Result

The paper proposes a **projective persistence criterion**.

A fibre
\[
\{c,q-c\}
\]
is declared physically admissible if and only if the canonical observable
\[
\sigma_{\mathrm{pair}}^{\mathrm{can}}(n)
\]
reaches a rank-dependent saturation threshold profile
\[
\sigma_{\mathrm{BI}}(n)
\]
within the effective cascade window
\[
[n_0,n_1]
\]
defined by the pre-saturation regime.

Under two structural hypotheses,

- **[H1]** \(\sigma_{\mathrm{pair}}^{\mathrm{can}}(n)\) is a monotone
  function of an effective fibre-level amplitude
- **[H2]** this amplitude inherits the per-mode envelope
  \[
  A_n^{\max}=\frac{c_{\mathrm{BI}}}{\sqrt{\lambda_n}},
  \]
  which is conditional on the capacity axiom [A-cap] of BornInfeld and on a second-order oscillatory sector
  (under the first-order relaxation flow the rate of a mode is \(\lambda_n A_n\)); it is sufficient, not
  necessary, and for superpositions [A-cap] bounds the sum, not each mode,

the threshold \(\sigma_{\mathrm{BI}}(n)=\Phi(A_n^{\max})\) is a profile in \(n\).
For a continuous non-decreasing profile, the persistence condition is equivalent to an exponent window
\[
\delta_{\mathrm{pair}} \in [\delta_{\min},\delta_{\max}]
\]
with endpoints determined by \(\sigma_{\mathrm{BI}}(n_1)\), \(\sigma_{\mathrm{BI}}(n_0)\), \(n_0\), and \(n_1\)
(possibly empty); without monotonicity the endpoint conditions are only sufficient.

The contribution of O20 is therefore precise:

> it does not yet derive the saturation threshold from first principles,  
> it identifies the structural criterion that a physical fibre-level observable
> must satisfy in order to belong to the admissible sub-spectrum.

# Main Structural Results

## 1. Observable hierarchy fixed

The paper starts from the hierarchy established by O12–O19:

- raw cumulative span
  \[
  \Sigma^{(c)}(n)
  \]
- normalised block observable
  \[
  \sigma_c(n)
  \]
- pair observable
  \[
  \sigma_{\mathrm{pair}}(n)=\sigma_c(n)\,\sigma_{q-c}(n)
  \]
- canonical pair observable
  \[
  \sigma_{\mathrm{pair}}^{\mathrm{can}}(n)
  \]

The key point is:

> O20 does not redefine the observable.  
> It uses the canonical fibre-level observable proposed by O19, whose normalisation is open.

## 2. Block-level mismatch is now definitively bypassed

The paper recalls that:

- the block-level exponent
  \[
  \hat{\delta}_{\mathrm{exact}} \approx 3.72
  \]
  lies below the historical comparison range, which is not a necessary physical-rate condition
- O15 studies specified conditional reweighting and aggregation procedures for the block data
- O16–O18 motivate the pair-level observable (the reading of pairs as fibres of \(\Pi\)
  remains the open bridge of O18 Remark 3.2)
- O19 proposes a canonical amplitude normalisation for this pair-level observable, not established as pipeline independent

O20 studies a pair-level observable; this change alone does not select a physical rate.

## 3. Conditional persistence criterion

The central proposition states that, under [H1] and [H2], a fibre is
**projectively persistent** if and only if there exists
\[
n^* \in [n_0,n_1]
\]
such that
\[
\sigma_{\mathrm{pair}}^{\mathrm{can}}(n^*)=\sigma_{\mathrm{BI}}(n^*).
\]

Under the power-law ansatz (an input for the uncorrected pair observable; O19's canonical normalisation is not established as pipeline independent)
\[
\sigma_{\mathrm{pair}}^{\mathrm{can}}(n)\sim C\,n^{-\delta_{\mathrm{pair}}},
\]
and a continuous non-decreasing profile \(\sigma_{\mathrm{BI}}(n)\), the crossing is unique when it exists and
\[
\delta_{\mathrm{pair}}
\in
\left[
\frac{\log(C/\sigma_{\mathrm{BI}}(n_1))}{\log n_1},
\frac{\log(C/\sigma_{\mathrm{BI}}(n_0))}{\log n_0}
\right].
\]
Only for a constant threshold \(\sigma_{\mathrm{BI}}\) is the crossing rank explicit,
\[
n^*(\delta_{\mathrm{pair}})
=
\left(\frac{C}{\sigma_{\mathrm{BI}}}\right)^{1/\delta_{\mathrm{pair}}}.
\]

## 4. No derived numerical lower endpoint

The doubling identity $\delta_{\mathrm{pair}}=2\delta_c$ does not select $\delta_c$ or the number 7.4.
A supplied value near 7.44 lies in the historical comparison range, but does not fix the lower endpoint
of the threshold interval.

## 5. No reciprocal inference of an upper endpoint

The value 10.6 is not an endpoint consequence of O6/O7 or of the persistence hypotheses.
The old equality cannot be used to infer it from $\beta^*\in(0.09,0.13)$.
The threshold, amplitude and cascade window must determine their own endpoints.

## 6. The central open problem is identified precisely

The main unresolved issue is now:

> derive the profile \(\sigma_{\mathrm{BI}}(n)\) from the capacity axiom
> \[
> |\partial_\tau \varphi_v|\le c_{\mathrm{BI}}
> \]
> together with a supplied second-order sector,
> without using the phenomenological window as input.

This is the key problem that separates a conditionally consistent persistence
window from a physical construction; supplying the threshold alone would not select numerical endpoints.

# Mathematical Role of O20

The mathematical contribution is a symbolic threshold-crossing interval under explicit premises.
It does not convert $[7.4,10.6]$ into a derived physical selection window.

More precisely, the paper does the following:

- imports the canonical observable proposed in O19, conditional on its open case
- formulates two explicit structural hypotheses
- derives a necessary and sufficient threshold-crossing condition
- translates that condition into an admissible interval for
  \(\delta_{\mathrm{pair}}\)
- shows that a supplied value such as the historical \(\delta_{\mathrm{pair}} \approx 7.44\)
  can be compared numerically with the historical range, without fixing either endpoint

The central point is:

> O20 is not a paper about changing the exponent,  
> but about assigning a structural admissibility criterion to it.

# Epistemic Structure of the Paper

A major feature of O20 is that it separates clearly:

## Established input

- a power-law regime for the uncorrected pair observable
- the necessity of the pair-level observable (its fibre reading is an open bridge, O18 Remark 3.2)

## Conditional proposal

- the canonical amplitude normalisation proposed in O19 (not established as pipeline independent, Open Problem 7.2)
- the identification of persistence with threshold crossing
- the interpretation of
  \(\sigma_{\mathrm{pair}}^{\mathrm{can}}(n)\)
  as a monotone image of a fibre-level amplitude
- the rank-dependent threshold profile \(\sigma_{\mathrm{BI}}(n)\) at the fibre level

## Open problems

- derive the threshold \(\sigma_{\mathrm{BI}}\) intrinsically
- derive the monotone correspondence between span-based redundancy and
  fibre-level amplitude
- determine the large-\(q\) stability of the persistence window

This epistemic separation is part of the contribution of O20 itself.

# Interpretation of the Result

The conceptual significance of O20 is that the question is no longer:

> Why is \(\delta_{\mathrm{pair}}\) numerically close to the target window?

but instead:

> Under what structural condition does a fibre-level observable belong to the
> physical sub-spectrum?

This shifts the programme:

- from exponent extraction
- to admissibility selection
- from empirical compatibility
- to projective persistence

O20 therefore plays the role of a structural bridge between:

- the observable identification programme of O16–O19
- and the dynamical \(\delta_{\mathrm{pair}}\to\beta^*\) programme of O21

# Structural Role of O20

O20 occupies a very specific place in the O-series:

- **O16**: pair observable identified
- **O17**: pair dynamics derived
- **O18**: Born–Infeld parity established as a covariance of the response family; the fibre identification
  stated as an open problem
- **O19**: canonical amplitude normalisation proposed, not established as pipeline independent
- **O20**: conditional threshold-crossing template, with no selected numerical exponent window

Thus:

- the observable is structurally motivated (its fibre reading remains an open bridge)
- the amplitude normalisation is an open proposal
- a supplied threshold defines a symbolic crossing interval; its physical interpretation remains conditional

Neither the persistence criterion nor a later fibre identification repairs the false O6/O7 equality.
The reciprocal evaluation remains a legacy numerical comparison.

# What O20 Adds

- explicit formulation of the **projective persistence criterion**
- explicit statement of hypotheses **[H1]** and **[H2]**
- derivation of the crossing-rank condition
  \[
  \exists\,n^*\in[n_0,n_1]:
  \sigma_{\mathrm{pair}}^{\mathrm{can}}(n^*)=\sigma_{\mathrm{BI}}
  \]
- derivation of the induced exponent window
  \[
  \delta_{\mathrm{pair}} \in [\delta_{\min},\delta_{\max}]
  \]
- separation of the symbolic interval from the historical benchmarks 7.4 and 10.6
- withdrawal of the inference of either endpoint from doubling or the former reciprocal equality
- explicit identification of the intrinsic derivation of
  \(\sigma_{\mathrm{BI}}\) as the central open problem
- a fully explicit separation between:
    - what is established
    - what is proposed
    - what remains open

# Outcome

The spectral admissibility framework is now:

- parity-equivariant at the Born–Infeld level (**O18**), with the fibre identification open
- amplitude normalisation proposed, not established as pipeline independent (**O19**)
- persistence-level structured (**O20**)

The pair observable is now:

- structurally motivated (fibre identification open, O18 Problem 2.8)
- normalised by an open proposal
- equipped with a conditional physical admissibility criterion

# Residual Open Problems

The main remaining questions are now:

1. **Intrinsic derivation of \(\sigma_{\mathrm{BI}}\)**  
   Derive \(\sigma_{\mathrm{BI}}(n)\) from [A-cap] together with a supplied
   second-order sector

2. **Derivation of the monotone amplitude correspondence**  
   Prove the link between Gram–Schmidt redundancy growth and a fibre-level
   saturating amplitude

3. **Large-\(q\) stability of the persistence window**  
   Determine whether the selected sub-spectrum remains stable in the
   large-prime limit

4. **Capacity-to-rate boundary (O21)**
   Neither shell alignment nor an additional transport identification implies the reciprocal equality.
   A physical rate needs an independently justified growth carrier and selection mechanism.

5. **Extension beyond the current Weil/Heisenberg setting**  
   Determine how universal the persistence criterion is across broader
   admissibility models

# Status

The programme is now:

- observationally well-defined (**O17**)
- parity-equivariant, with the fibre identification stated as an open problem (**O18**)
- with an open canonical normalisation (**O19**)
- conditionally selection-based (**O20**)

Remaining work is now concentrated on:

- deriving the persistence threshold from substrate dynamics
- deriving the monotone amplitude correspondence
- completing the fibre-level cascade interpretation
- extending the analysis beyond the present spectral realisation

# Repository Structure

```text
paper/
├── out/      # Compiled O20 PDF
├── tex/      # LaTeX sources
└── README.md
```
# Citation

If you reference this work, please cite:

J. Beau,
Projective Persistence and the Physical Sub-Spectrum:
A Dynamical Selection Criterion for the Capacity Exponent,
Zenodo, 2026.

# Acknowledgements

Portions of the derivations, conceptual synthesis, numerical strategy,
and editorial refinement benefited from iterative interactions with
large language models used as analytical assistants.
All theoretical results, computations, and interpretations remain the
sole responsibility of the author.

# Contributions

This repository is intended as a research reference.

Critical feedback, independent verification, and further analysis of:

- projective persistence
- fibre-level admissibility
- Born–Infeld saturation thresholds
- canonical pair observables

are welcome.

Please open an issue to discuss conceptual points,
technical details, or possible extensions.
