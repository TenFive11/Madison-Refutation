# THE FOUNDING CHARTER OF THE GUILD OF KARMA KARDS
## v2 — Corrected Edition for Signature

**Date:** 2026-12-30
**Version:** v2 (supersedes v0.5.2 upon signing)
**Previous certified edition:** Guild of Karma Kards Founding Charter v0.5.2, archived unchanged, SHA-256 `4bc88a6413ab50d9fef8ca87d0f8c68008e6db5063eae53f4f92ddba5b9ff526`
**Legal Vehicle:** Uniform Unincorporated Nonprofit Association under North Carolina General Statutes Chapter 59B
**Status:** Ready for OG Congress wet-run signatures
**Changes in v2:** Subsection 3.2.2 now precedes subsection 3.2.7 without changing either subsection number; the §6.3 document version now identifies this edition; the inline account of faction cites James Madison in Federalist Nos. 10 and 14, both written by Madison.
**Earlier diff from v0.5.1:** 4 Madison Review Board amendments inline (§3.I14 coordinated abstention cap; §3.2.7 re-attestation; §4.10 key-directory rotation; §3.2.2 leaderboard prohibition). 2 new specimen modules (`coordinated_abstention_cap.py`, `reattestation.py`). Madison Refutation score: **VERY_STRONG (7.92/10)**.

**The card is the interface. The Charter is the covenant. The engine is the witness.**

---

## LICENSING

**Software and engine** (including Brigade Production v1.2): AGPL-3.0-or-later
**Charter text:** CC-BY-SA-4.0
**License integrity clause:** Any modified version of the engine must preserve the constitutional invariants in this Charter and treat this document as corresponding source under AGPL §13 for network distribution compliance.

---

## SECTION 0 — RATIFICATION META

This document is canonicalized as UTF-8 with LF line endings, trailing whitespace stripped, with a single trailing newline. The master manifest SHA-256 is computed over the canonicalized form.

**Master Manifest SHA-256:** `<computed at signing — see signature table>`
**Signature algorithm:** Ed25519 (RFC 8032)
**Minimum signatories:** 5 of the named Founding Circle (see §6).

---

## SECTION 1 — PREAMBLE & INVIOLATE PRINCIPLES

The Guild exists to route resources through verifiable human generosity without debt, surveillance, or representation.

### 1.1 The Seven Inviolate Principles

Locked by Forward-Carryover and may not be weakened except by unanimous consent of the Membership.

1. Knowledge is universally available to every member.
2. Representation is obsolete.
3. All voting is strictly 1/1 and ranked-choice.
4. Good / Better / Best: No act shall create a net loss for any participant.
5. The Elder Board is advisory only and holds zero extra vote weight. It illuminates; it does not govern.
6. Generosity vectors are non-fungible (Invariant I9).
7. All prior principles remain in full effect.

### 1.2 Legal Home

The Guild operates as a Uniform Unincorporated Nonprofit Association under North Carolina General Statutes Chapter 59B. This Charter is the sole governing instrument. The association is a separate legal entity with standing; members are not personally liable for the obligations of the Guild solely by reason of membership.

### 1.3 Inspirations and Acknowledgments

The Guild is inspired by and gratefully acknowledges the Kaianere'kó:wa (Great Law of Peace) of the Haudenosaunee Confederacy, pending formal consultation per UNDRIP Article 31. Reference is acknowledgment, not appropriation; no claim of authority over Indigenous law is made or implied.

### 1.4 Tax and Securities Disclaimers

Advancement within the Guild — including reputational tier, generosity vector, or claim on the latent benefit pool — is non-economic in character and confers reputation only. It is not compensation for services within the meaning of IRS Publication 525, not a security under the Securities Act of 1933 or analogous state law, and not a debt instrument. No member shall represent advancement as an investment, a guarantee of return, or grounds for solicitation of capital.

### 1.5 Abstention as Protected Liberty *(ethics patch — Singer, de Beauvoir, hooks)*

Abstention from voting, participation, or any Guild process is a protected liberty. It is never grounds for demotion, exclusion, resource penalty, public censure, or moral condemnation. Refusal, delay, and ambivalence are valid expressions of freedom. The opt-out pain signal (§3 Mathematical Invariants) is **diagnostic only** and does not constitute misconduct, lack of virtue, or forfeiture of standing.

### 1.6 No Metric Is Sovereign *(ethics patch — Žižek, Arendt, Le Guin)*

No metric, score, ledger value, clarity index, board trust, critic satisfaction, or other technical output possesses moral or governance authority. All technical outputs remain advisory unless ratified through the Guild's 1/1 process. The Brigade Production engine, the Vinegar Tasters suite, and any future witness layer are tools that inform deliberation; they never replace it.

### 1.7 Minimal Bureaucracy *(ethics patch — Kropotkin, Graeber, White)*

Every rule, mechanism, and procedure shall be no more bureaucratic than necessary to prevent domination, fraud, or capture. When two procedures provide equivalent protection, the Guild shall prefer the simpler and less coercive one. No emergency logic is permanent. No interpretive class is permanent. Procedural layers do not grow without sunset review at intervals not exceeding three years.

### 1.8 Capabilities and Non-Domination *(ethics patch — Nussbaum, Singer)*

The Guild shall not knowingly increase severe suffering or capability deprivation where practicable alternatives exist. This obligation extends to disabled members, members in dependency, and — to the extent it bears on Guild action — sentient nonhuman life. Reasonable accommodation, plain-language alternatives, and assistive participation paths are required, not optional.

### 1.9 Plurality and Locality *(ethics patch — Appiah, Le Guin)*

The Guild respects plural identities, languages, and local practices so long as they do not impose domination or hidden hierarchy. No single cultural style, dialect, ritual aesthetic, or technical idiom shall become the implied norm. Translation, interpretation, and accessibility are obligations of the whole, not burdens on the speaker.

### 1.10 Latent Benefits Are Not Debt *(ethics patch — Parfit, Graeber)*

Latent benefits accrued under §3 are non-debt claims. They are non-transferable, non-collateralizable, non-forfeitable, and never grounds for coercion against the unaware. No member is owed participation; no participation is owed in exchange for accrued benefit. The pool is gifted, not lent.

### 1.11 Care, Repair, and Truthful Speech *(ethics patch — hooks, Butler)*

The Guild practices mutual aid through care, repair, humility, and truthful speech. Humiliation, moralized compliance, public shaming, and coerced confession are incompatible with this Charter. Recovery from harm — whether harm to or by a member — is structured around restoration, apology, and durable record correction.

### 1.12 Threshold-plus-Trend *(ethics patch — Sen)*

Fixed thresholds in this Charter (72 hours, 96%, health gate, etc.) are operational defaults, not moral absolutes. Where feasible, the Guild evaluates trend, variance, and context alongside any threshold crossing. A single threshold event is never the whole story.

### 1.13 Embodied and Contingent Participation *(ethics patch — Butler)*

The Guild recognizes that participation, silence, recovery, and identity are contingent, embodied, and context-dependent. None is a moral essence. Coherent performance is not a precondition for membership or standing.

---

## SECTION 2 — GOVERNANCE ARCHITECTURE

### 2.1 The 1/1 Vote

Every capable sentient member receives one non-fungible participation token (the "penny") per decision cycle. Spending the token constitutes a ranked-choice vote. Abstention is protected per §1.5 and contributes to opt-out pain telemetry as diagnostic signal only.

### 2.2 Elder Board — Illumination Only

An advisory body of eleven seats. The Board publishes public reasoning, context, and dissents (the continually ongoing Federalist Papers). It holds no decision power, no extra vote weight, and no agenda-setting authority. Its function is illumination, never governance. Membership rotates by lot among willing volunteers; no concentration of seats by household, employer, or jurisdiction is permitted.

### 2.3 Principled Objection

An objection grounded explicitly in one of the Seven Principles carries blocking power. If its facial grounding is disputed, the Watchdog rules within 72 hours on facial validity only — never on the merits. A facially invalid objection has no blocking effect and the underlying motion resumes immediately. The Watchdog ruling is itself reviewable by 1/1 vote.

### 2.4 The Health Gate

The engine shall not generate latent surplus in any cycle in which system health falls below the threshold **H ≥ 0.40**. This is a mandatory invariant, not advisory. The threshold may be adjusted only by 1/1 ranked-choice vote with quorum.

### 2.5 Ratification and Amendment

The Seven Inviolate Principles are ratified by unanimous consent of the Founding Circle and may thereafter be amended only by unanimous consent of the active Membership.

Any provision **outside** the Seven Inviolate Principles may be amended by:
- A 1/1 ranked-choice vote of the Membership,
- with **quorum ≥ 50%** of active members,
- and **supermajority approval ≥ 67%** of votes cast,
- after a public notice period of ≥ 21 days,
- with the proposed redline published in canonical form alongside its SHA-256 hash.

The Watchdog confirms procedural compliance only; substantive merit is for the Membership.

### 2.6 Member Restoration and Key Continuity

A member whose key is compromised, lost, or restored shall undergo fresh signing under the Guild's signing gate (§3 Sybil Guard). Restoration preserves identity continuity where legally permissible and never grants extra vote weight or retroactive benefit not already accrued.

### 2.7 Quorum Lapse

If a motion fails to reach quorum within its notice period, it lapses and may be re-noticed once after a delay of not less than 7 days. Repeated quorum failure on the same proposal within 90 days is itself a signal and shall be reflected in opt-out pain telemetry without prejudice to any individual member.

### 2.8 Wrongful Suspension Remedy

Any wrongful suspension, exclusion, or denial of standing shall be remedied by:
- Public apology in the Guild record,
- Restoration credit equal to **2× the lost time** at the prevailing latent allocation rate,
- Durable annotation of the original adverse action with cross-reference to the reversal,
- No barrier to subsequent participation, voting, or claim,
- No collateral consequence (e.g., no trust-score deduction, no ledger flag).

The remedy is automatic upon the Watchdog's facial finding of wrongful action; subsequent merits review is by 1/1 vote.

---

## SECTION 3 — ENGINE, CARDS & RESILIENCE

### 3.1 Mathematical Invariants

All invariants are provided as GuiTor-clean, standalone Python modules in the Technical Appendix and the `/modules/` directory of the Guild repository:

| Module | Purpose | SHA-256 (recorded at signing) |
|---|---|---|
| `generosity_signal.py` | 5-dim non-fungible vector with single-source cap (I3, I9) | *recorded in §6* |
| `novelty_decay.py` | Exponential decay of repeated transfers | *recorded in §6* |
| `closed_loop_penalty.py` | Extraction-cycle detection (length ≥ 3 only) | *recorded in §6* |
| `latent_benefit_allocation.py` | Health-gated, time-weighted, conservation-preserving | *recorded in §6* |
| `opt_out_pain.py` | Quadratic + momentum diagnostic friction | *recorded in §6* |
| `voting_clarity.py` | EMA + variance pre-consensus telemetry | *recorded in §6* |
| `sybil_guard_v1.py` | Proof-of-Presence ≥3 distinct NFC taps | *recorded in §6* |
| `reattestation.py` | 180-day Proof-of-Presence renewal (Madison Amend. 2) | *recorded in §6* |
| `manual_witness_protocol.py` | 72-hour blindness fallback with idempotent merge | *recorded in §6* |
| `pseudonymization.py` | GDPR Art.17 / CCPA §1798.105 compliance layer | *recorded in §6* |
| `coordinated_abstention_cap.py` | 30% faction-share cap on opt-out pain (Madison Amend. 1) | *recorded in §6* |

### 3.2.2 No Leaderboard Rule (Madison Review Amendment 4 — Le Guin)

The Guild shall not publish any leaderboard, ranking, or scoreboard that sorts members by XP, tier, generosity-vector magnitude, or any other progress metric. Only anonymized aggregate statistics (mean, median, distribution, time-series) may be published. Tier display in the cardholder's own UI is optional and self-controlled. This prevents status hierarchy from emerging structurally from the advancement system.

### 3.2.7 Sybil Guard — Proof-of-Presence

To transition from unaware to aware status or claim latent benefits, an applicant must provide cryptographic evidence of physical interaction with **at least three distinct verified aware members** via NFC proximity taps. Each tap must be:

- Signed by the verifying member's Ed25519 key,
- Unique by nonce (the consumed-nonce ledger blocks replay),
- From a tapper distinct from the applicant (no self-tap),
- Within the active window (default 7 days),
- Counted at most once per tapper.

**Re-attestation requirement (Madison Review Amendment 2 — Hamilton).** Members in good standing must re-attest physical presence every **180 days** by performing at least one valid NFC tap with a distinct active (non-dormant) member. Failure to re-attest within the window marks the member as **dormant**; dormant members cannot claim latent surplus until they re-attest. Dormant members may not serve as tappers for activation or re-attestation of others. Re-attestation requires only a single fresh tap; the full 3-tap threshold applies only to initial activation.

Reference module: `reattestation.py` (Theorem RA — bounded dormancy under regular tapping).

### 3.4 Manual Witness Protocol

If the engine fails to produce a verifiable digest for **more than 72 consecutive hours**, it is deemed legally blind. Manual Ed25519-signed ledger entries are accepted as **provisional** records only. Upon engine restoration, manual entries are reconciled with the automated ledger using idempotent, commutative CRDT-style merging (Theorem M, see specimen).

### 3.8 Federation and Equality

The Guild may operate through federated clusters with asynchronous reconciliation. **No cluster, implementation layer, deployment region, or technical role shall be deemed a representative body with superior vote weight.** Federation is a substrate concern; sovereignty remains 1/1.

### 3.9 Pseudonymization Path *(GDPR Art.17 / CCPA §1798.105)*

The on-chain ledger stores only pseudonymous identifiers (per-member-salted SHA-256 of public keys). A separate, deletable off-chain identity mapping links pseudonyms to identity. On request under GDPR Art.17, CCPA §1798.105, or analogous law, the off-chain mapping for that member is erased; on-chain entries remain (preserving ledger integrity) but are no longer linkable to identity (Theorem P, see specimen). Erasure is a member right, exercisable at any time without explanation.

### 3.10 Brigade Production v1.2 Integration

The observational witness layer (Brigade Production v1.2) reaches the 96% epiphany gate on sustained clear signals via three convergence paths: ConsensusBoard (unanimity reward, Theorem AC*), AdaptiveCritic (peak-hold + 0.99 EWMA, Theorem PH), and DreamSeeder. This provides verifiable convergence telemetry for governance health.

**This is monitoring, not authority.** Per §1.6, the engine's outputs are advisory.

`brigade_production_v12.py` SHA-256 is recorded in §6 alongside specimen module hashes.

### 3.I14 Coordinated Abstention Cap (Madison Review Amendment 1 — Madison)

No identifiable faction or colluding group may contribute more than **30%** of the total opt-out pain $\pi_t$ in any rolling **6-month window** (≈26 weekly cycles). Faction affiliation is computed via the closed-loop detection (§3 Mathematical Invariants, `closed_loop_penalty.py`) and the single-source cap on generosity vectors (Invariant I3).

If the threshold is exceeded:
1. The latent-benefit pool $P_t$ is **frozen** for the remainder of the cycle (no new surplus generation),
2. The Watchdog is **notified** with a public log entry naming the faction, share, cap, and cycle index,
3. The Elder Board may publish optional commentary; no automatic punitive action is taken against any individual member (per §1.5 protected abstention).

The purpose is to prevent surplus farming by coordinated abstention — a 21st-century form of the faction described by James Madison in The Federalist No. 10 (November 22, 1787); Madison also discusses the extent of a republic in The Federalist No. 14 (November 30, 1787). Reference module: `coordinated_abstention_cap.py` (Theorem CAC — bounded faction surplus).

### 4.10 Key Directory Transparency (Madison Review Amendment 3 — Žižek)

The public key directory is maintained by a committee of **three (3)** members drawn by **public random lot every three (3) months**. No member may serve more than one consecutive term; a one-term cooling-off period applies before re-eligibility.

All additions, removals, and directory operations are recorded on the public ledger with Ed25519 signatures from a **majority (2 of 3)** of the seated committee. The committee has no discretion to add a key without a recorded membership vote per §2.5 amendment process. Committee members serve under the same advisory limits as the Elder Board (§1.6: no metric is sovereign; §2.2: illumination, not governance).

This eliminates the "invisible committee of two" critique by making the directory committee:
- Time-bounded (3-month terms),
- Lot-selected (no self-perpetuation),
- Threshold-signed (no unilateral action),
- Publicly logged (no covert operations).

---

## SECTION 4 — SURVIVAL & SEVERABILITY

If any provision of this Charter is held invalid or unenforceable in any jurisdiction, that provision shall be severed to the minimum extent necessary, and the remainder shall survive and continue in full force and effect.

Obligations that are remedial, fiduciary, confidentiality-based, restorative, or enforcement-based survive termination, challenge, dissolution, or reorganization unless expressly stated otherwise.

The Charter shall be construed and enforced under the strictest applicable law with principles of comity and severability. The operative test is whether a reasonable member would understand the covenant to bind regardless of geographic relocation.

This Charter shall be governed by the law of the State of North Carolina, without prejudice to applicable mandatory law in any jurisdiction where the Guild operates or a member resides. Disputes arising under this Charter shall first be resolved through the Guild's internal consent-and-objection procedure (§2.3), and only thereafter may be submitted to binding arbitration under the JAMS International Rules.

---

## SECTION 5 — TECHNICAL APPENDIX

### 5.1 Independent Verification

All specimen modules are GuiTor-clean (pure Python 3 standard library, no third-party dependencies, deterministic test suites). Each module includes:

- A docstring stating its mathematical definition, invariants, and proofs.
- A `_self_test()` function returning `(passed, failed)`.
- An `if __name__ == "__main__":` block exiting nonzero on failure.

The full test suite is run by `run_full_test_suite.py`, which produces:

- A composite Markdown report (`reports/CHARTER_v051_TEST_REPORT.md`).
- A JSON digest (`reports/test_results.json`).
- A canonicalized Charter copy and its SHA-256 (`reports/guild_charter_v0_5_1_canonical.md`).

### 5.2 Reproducibility

- Python 3.10+ recommended.
- All randomness uses explicit seeds.
- All hashes are over canonicalized UTF-8 / LF / trailing-whitespace-stripped text.
- All Brigade simulations use the deterministic seed `0xE7C3A1F9` derived from `SHA256("GKK_CONGRESS_2026-04-19")[:8]`.

### 5.3 Mathematical Invariants Summary

See specimen module docstrings for complete proofs. Key results:

- **Conservation (latent allocator):** $\sum_i C_i = P_t$ — pool exactly distributed.
- **Monotone silence:** $\tau_i > \tau_j \Rightarrow C_i > C_j$.
- **Health gate:** $H_t < 0.40 \Rightarrow \Delta P = 0$.
- **Sybil resistance:** activation requires 3+ distinct compromised Ed25519 keys.
- **Witness continuity:** reconciliation is idempotent (Theorem M).
- **Erasure unlinkability:** post-erasure, pseudonym → identity is computationally infeasible (Theorem P).
- **Closed-loop:** 2-cycles exempt; cycles of length ≥ 3 incur penalty $(n - 2) \cdot k \cdot w_{\min}$.
- **Epiphany gate (Brigade):** ConsensusBoard reaches `trust ≥ 0.96` in 230 unanimity ticks (Theorem AC*); AdaptiveCritic peak-hold gives `sat ≥ 0.96` persistence at decay 0.99 (Theorem PH).

---

## SECTION 6 — FOUNDING CIRCLE & SIGNATURES

### 6.1 Founding Circle Hardening

The complete Founding Circle list is published below before key collection begins. New keys require a recorded membership vote.

If a founding signatory dies, becomes incapacitated, or cannot sign within **180 days of opening of signing**, the remaining available signatories may ratify by unanimous vote of the available signatories after **90 days of public notice**, provided **at least 5 signatories remain**.

Bilateral attestation: each prospective signatory's Ed25519 public key must be attested by two existing aware members before being added to the directory.

### 6.2 Founding Circle (Named List — to be completed before signing)

| # | Founding Member (Name) | Public Key (Ed25519) | Bilateral Attesters |
|---|---|---|---|
| 1 | *(to be filled)* | *(to be filled)* | *(2 aware members)* |
| 2 |  |  |  |
| 3 |  |  |  |
| 4 |  |  |  |
| 5 |  |  |  |
| 6 |  |  |  |
| 7 |  |  |  |
| 8 |  |  |  |
| 9 |  |  |  |
| 10 |  |  |  |
| 11 |  |  |  |

### 6.3 Master Manifest

**Document:** Guild of Karma Kards Founding Charter v2 — Corrected Edition for Signature
**Date:** 2026-12-30
**Canonicalization:** UTF-8, LF line endings, trailing whitespace stripped, single trailing newline
**Hash algorithm:** SHA-256 (recorded by `run_full_test_suite.py` at the time of canonicalization)
**Module hashes:** recorded in companion file `reports/test_results.json` at the same run

**Master Manifest SHA-256:** *(computed at signing — see §0 and `reports/test_results.json`)*

### 6.4 Signature Table

Signatures are over the canonicalized master manifest hash. Minimum threshold: 5 signatories.

| # | Legal Name | Ed25519 Public Key | Signature | Timestamp (UTC) | Jurisdiction |
|---|---|---|---|---|---|
| 1 |  |  |  |  |  |
| 2 |  |  |  |  |  |
| 3 |  |  |  |  |  |
| 4 |  |  |  |  |  |
| 5 |  |  |  |  |  |
| 6 |  |  |  |  |  |
| 7 |  |  |  |  |  |
| 8 |  |  |  |  |  |
| 9 |  |  |  |  |  |
| 10 |  |  |  |  |  |
| 11 |  |  |  |  |  |

### 6.5 Ratification Statement

By signing above, each Founding Circle member ratifies this Charter as the governing instrument of the Guild of Karma Kards and agrees that the signed manifest constitutes the authoritative record of adoption.

---

## FOOTER

*The card is the interface. The Charter is the covenant. The engine is the witness. The witness does not govern.*
