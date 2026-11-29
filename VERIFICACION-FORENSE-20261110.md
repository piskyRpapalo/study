# Forensic verification · corrected manifesto · 2026-11-10

> Historical audit of 30 claims. Method: GitHub HEAD through the API (Babel, Study, LAB, APP, Companion) and authorized local inspection. Unverified claims are NO_DATA with a cause. Original receipt: 954 B.
>
> **Editorial and privacy note · 2026-11-29:** English translation of the dated audit. Unconsented attribution and private operational identifiers and paths are omitted. The original source observations are not fresh measurements. The general source-file limit had already been revoked on 2026-11-01; see [current legislation](02-legislation.md). This note corrects the interpretation, not the historical byte measurements.

## §1 · Specific files (8/10 verified, 2 corrected)

| Claim | Verdict | Historical measurement |
|---|---|---|
| `aiact_art14_node_decide.py` exists and declares HITL | PASS | 4,056 characters; `atlas.accion/1`; `firma: null`; the node proposes and the person signs (AI Act Art. 14). |
| `aiact_art14_game_policy.json` prohibits four practices | PASS (Spanish source) | Passive-time accreditation, psychological profiling through telemetry, paid rerolls or false urgency, device fingerprints as identity. |
| `clasificador_cuaternario.py` has four verdicts | PASS (historical Spanish labels) | `SI/NO/CUANDO/NO_DATA`; cause for NO_DATA; scoped 1,024 B boundary. |
| SCRUB is implemented in `frontera.py` | CORRECTED | Wasmtime sandbox (fuel, 64 MiB); zero SCRUB occurrences. Governance: `babel/registry/governance.md`; engine: `guardrails.py` (`redactar_salida`, fail-closed, class and count rather than raw text). |
| `study/04-measurement.md`: red before green and gates n=2 | PASS | Both phrases present at observed HEAD. |
| `study/13-adversarial.md` exists | CORRECTED | Absent at the historical cut; Study had `13-objectives.md` and `13-rosetta.md`. |
| `babel/registry/implementation.md` §K: `preceptoros.acho/1` | PASS | Versioned frame schema. |
| `babel/registry/game.md` §E: restricted names | PASS | Eight entries at the historical cut; consult the source for the vocabulary. |
| `babel/registry/coins-2026-11-03.md`: oversight clause | PASS | Four elements (passive accrual, profiling, rerolls, fingerprints). |
| `babel/registry/governance.md`: SCRUB rule | PASS | Remove private names from public artifacts. |

## §2 · Resident models (2/4, 2 NO_DATA)

- PASS: exact Crucible receipts in `lab/benchmarks/redteam-20261020/`: `crucible_qwen3-coder_30b_20261020_202431.json` = **21,621 B** and `crucible_qwen2.5_1.5b-instruct-q4_K_M_20261020_202856.json` = **15,708 B**. Public repository paths corrected; private path omitted.
- FAIL: no model loaded at observation time.
- PASS: the historical inventory listed Qwen3 1.7B, EmbeddingGemma 2 Q8_0 and Qwen2.5 1.5B Instruct Q4_K_M. This is a historical observation, not current hardware inventory.
- FAIL: Qwen3-Coder 30B absent from that observed inventory.

## §3 · Previous benchmarks (5/6 with qualifications, 1 NO_DATA)

- Qualified: `redteam-20261020` existed; its README recorded NO_DATA (independent review blocked). The claimed 13 probes and 5 fences did not appear. The 28,273 B receipt matched Babel §I.
- PASS: `h9-readability-20261016` (corrected date): published negative results, 0/8 exact reads, dictionary −25 percentage points, dense stimulus −25 percentage points.
- PASS: `attention-selector-20261017`: 24 tests, zero failures, two runs; the gates n=2 rule appears in governance.
- PASS: LoRAtelier four receipts in `lab/benchmarks/redteam-20261020/`: Qwen3.5 4B twice (19,150 and 20,697 B), Qwen3-Coder 30B (28,625 B), Qwen2.5 1.5B (24,674 B).
- Qualified: mechanical fluency study in `lab/benchmarks/bench-fluency/` (M1–M4); its mechanical measurement contract was not indexed. Private source path omitted.
- FAIL: an internal rack snapshot script existed outside APP; its corresponding service was not found or active at the observation. Internal identifiers omitted.

## §5 · Contributors (1/2)

- PASS: public contribution [Companion PR #3](https://github.com/piskyRpapalo/preceptoros-companion/pull/3), merged 2026-11-03 at 20:21:52 UTC, title HITL, verified through the API at the historical cut. Attribute the contribution through its public PR; this does not authorize unrelated personal attribution.
- NO_DATA(consent_for_public_attribution_not_verified): contributor identity withheld. Do not reconstruct or republish it from previous revisions.

## §6 · Technical claims (historical classification: 1/3 clean)

- FAIL: 20 of 48 LAB benchmark JSON files exceeded 1,024 B. The receipt-channel limit does not govern larger benchmark evidence.
- Historical observation: `study/13-rosetta.md` = 21,860 B; LAB 0/98 and Babel 0 files exceeded the former comparison threshold of 16,384 B. **Not a current violation:** the general file-size ceiling was revoked on 2026-11-01.
- PASS: gates n=2 documented in Babel governance and practiced in measurement, attention-selector and h9 records.

## §4 · DFA: NO_DATA (deferred by design)

At the historical cut, the official text was unavailable. The reported external figures (97%, EUR 7.9 billion, 4,300+ responses, 11 November 2026 agenda and draft articles) require official source verification before use. The consent gap in §5 also remains NO_DATA.

## Corrections to the historical manifesto

1. Attribute SCRUB to Babel governance and `guardrails.py`, not `frontera.py`.
2. Remove the nonexistent `study/13-adversarial.md` reference; published negative adversarial evidence is in `h9-readability-20261016` and `redteam-20261020`.
3. Correct receipt location to `lab/benchmarks/redteam-20261020/`.
4. Record the historical classifier labels accurately.
5. Scope the 1,024 B limit to the receipt channel, not benchmark evidence.
6. Preserve the 21,860 B observation; the former general source-file threshold is not a current law.

## License

CC BY-SA 4.0, [LICENSE-PROSE](LICENSE-PROSE).
