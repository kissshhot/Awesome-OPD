# Recent Literature Search — 2026-12-26

Cutoff and access date: **2026-12-26 (UTC)**. Priority window: **2026-10-11 through 2026-12-26**. Working catalog before this update: **24c82bf**, with **114** unique papers. Original classification baseline: **70fe1f2**.

This update merges **4** reviewed paper contributions and adds **30** further papers, for **148** catalog entries. There are **25** new Methods entries and **9** new OPD Mechanism Analysis entries. All original headings, directions, paper placements, existing rows, and relative order are preserved. The [cumulative addition manifest](ADDITIONS_2026-10-10.json) contains **75** additions relative to the 73-paper original baseline. The [2026-10-10 search record](RECENT_SEARCH_2026-10-10.md) remains a historical snapshot.

## Discovery and Selection

Web searches used `"on-policy distillation" December 2026 arxiv`, `"on-policy self-distillation" November December 2026`, and `site:arxiv.org` combinations with `"on-policy distillation"` / `"on-policy self-distillation"` and October, November, or December 2026. Targeted late-December queries included `"on-policy distillation" "December 23, 2026"`, `"December 22, 2026"`, and `"December 18, 2026"`.

The [author-maintained OPD survey resource](https://github.com/nick7nlp/Awesome-LLM-On-Policy-Distillation) supplied discovery leads, not verification. Each included paper's original arXiv abstract and submission history was opened to verify its current title, author list, first submission, and latest revision available by the cutoff. Additional method passages were read for the five **M** entries below. General search and discovery indexes returned stale titles and version information in some cases; those were resolved against arXiv. This focused selection emphasizes multi-teacher consolidation, supervision quality and efficiency, agentic training, and OPSD failure mechanisms. It does not claim complete coverage of the window.

No results, code, training runs, or weights were reproduced. The **29 A** entries are abstract-and-metadata reviews; the **5 M** entries additionally cite inspected method passages in the [source audit](SOURCE_AUDIT.md). Historical entries were not all re-reviewed. The source-review date in the README is the date of this incremental pass.

## Merged Contributions

| PR | Paper | First submitted | Reviewed revision | Evidence |
| --- | --- | --- | --- | --- |
| [#2](https://github.com/kissshhot/Awesome-OPD/pull/2) | [More Methods, Better Agents?](https://arxiv.org/abs/2610.19789) | 2026-10-14 | v1 · 2026-10-14 | A; abstract/history and official code repository |
| [#3](https://github.com/kissshhot/Awesome-OPD/pull/3) | [MultiAgent-OPD](https://arxiv.org/abs/2610.23234) | 2026-10-16 | v2 · 2026-10-20 | M; Sections 3.2–3.3 |
| [#4](https://github.com/kissshhot/Awesome-OPD/pull/4) | [Rethinking Multi-Teacher Self-Distillation](https://arxiv.org/abs/2610.04272) | 2026-10-03 | v1 · 2026-10-03 | M; Section 3.1; earlier omission |
| [#5](https://github.com/kissshhot/Awesome-OPD/pull/5) | [MOPD-Bench](https://arxiv.org/abs/2612.36522) | 2026-12-22 | v1 · 2026-12-22 | M; Sections 3–6 and Appendix A.2 |

The four original contribution commits remain in the Git history. Merge commits and this literature update use `kissshhot <90437132+kissshhot@users.noreply.github.com>` as author and committer. Conflicts in counts, audit dates, and the cumulative manifest were resolved by retaining all distinct papers.

## Additional Papers

| Paper | First submitted | Reviewed revision | Placement | Evidence |
| --- | --- | --- | --- | --- |
| [VRSD](https://arxiv.org/abs/2610.16354) | 2026-10-12 | v1 · 2026-10-12 | Methods | A |
| [C-OPSD](https://arxiv.org/abs/2610.25842) | 2026-10-19 | v2 · 2026-11-03 | Methods | A |
| [On-Policy Self-Training](https://arxiv.org/abs/2610.32770) | 2026-10-23 | v1 · 2026-10-23 | Methods | A |
| [BOPD](https://arxiv.org/abs/2611.13680) | 2026-11-10 | v1 · 2026-11-10 | Methods | A |
| [OPD Learning Dynamics](https://arxiv.org/abs/2611.27125) | 2026-11-20 | v1 · 2026-11-20 | OPD Mechanism Analysis | A |
| [cOPD (Dual-Branch)](https://arxiv.org/abs/2611.28359) | 2026-11-20 | v1 · 2026-11-20 | Methods | A |
| [VOPD (Verifiable)](https://arxiv.org/abs/2611.30325) | 2026-11-23 | v2 · 2026-11-30 | Methods | A |
| [Branch and Consolidate](https://arxiv.org/abs/2611.32515) | 2026-11-24 | v2 · 2026-12-23 | Methods | M |
| [Uni-MOPD](https://arxiv.org/abs/2611.34397) | 2026-11-25 | v1 · 2026-11-25 | Methods | A |
| [CARE-OPD](https://arxiv.org/abs/2611.34756) | 2026-11-25 | v1 · 2026-11-25 | Methods | A |
| [LookAheadOPD](https://arxiv.org/abs/2611.38242) | 2026-11-27 | v1 · 2026-11-27 | Methods | A |
| [Moving Away to Think More / TRA](https://arxiv.org/abs/2611.38946) | 2026-11-28 | v2 · 2026-12-18 | OPD Mechanism Analysis | A |
| [AdaOPD (Prefix Replay)](https://arxiv.org/abs/2612.00078) | 2026-11-30 | v1 · 2026-11-30 | Methods | A |
| [OPSE](https://arxiv.org/abs/2612.00577) | 2026-11-30 | v1 · 2026-11-30 | Methods | A |
| [SSA](https://arxiv.org/abs/2612.01081) | 2026-12-01 | v1 · 2026-12-01 | Methods | A |
| [CP-MOPD](https://arxiv.org/abs/2612.01698) | 2026-12-01 | v1 · 2026-12-01 | Methods | A |
| [Recentering Thinking Models](https://arxiv.org/abs/2612.04920) | 2026-12-03 | v1 · 2026-12-03 | OPD Mechanism Analysis | A |
| [VISTA](https://arxiv.org/abs/2612.07534) | 2026-12-04 | v1 · 2026-12-04 | Methods | A |
| [ReActOPSD](https://arxiv.org/abs/2612.07712) | 2026-12-04 | v1 · 2026-12-04 | Methods | A |
| [DWC](https://arxiv.org/abs/2612.07748) | 2026-12-04 | v1 · 2026-12-04 | Methods | A |
| [CD-OPD](https://arxiv.org/abs/2612.08461) | 2026-12-05 | v2 · 2026-12-22 | Methods | A |
| [ECOS](https://arxiv.org/abs/2612.09310) | 2026-12-06 | v1 · 2026-12-06 | Methods | A |
| [Cox-OPD](https://arxiv.org/abs/2612.12553) | 2026-12-08 | v2 · 2026-12-09 | Methods | A |
| [Recovery, Transfer and Forgetting](https://arxiv.org/abs/2612.13544) | 2026-12-08 | v2 · 2026-12-10 | OPD Mechanism Analysis | A |
| [Reliable Worse Teachers](https://arxiv.org/abs/2612.15491) | 2026-12-09 | v1 · 2026-12-09 | Methods | A |
| [ResiSight](https://arxiv.org/abs/2612.16368) | 2026-12-10 | v1 · 2026-12-10 | Methods | A |
| [OPSD as Automatisation](https://arxiv.org/abs/2612.17319) | 2026-12-10 | v1 · 2026-12-10 | OPD Mechanism Analysis | A |
| [Post-Training Arithmetic](https://arxiv.org/abs/2612.17722) | 2026-12-10 | v1 · 2026-12-10 | OPD Mechanism Analysis | A |
| [MinCPSD](https://arxiv.org/abs/2612.17933) | 2026-12-11 | v2 · 2026-12-20 | Methods | M |
| [HI-OPD](https://arxiv.org/abs/2612.37194) | 2026-12-22 | v1 · 2026-12-22 | Methods | A |

## Revision and Scope Decisions

- **MinCPSD:** use the revised title and v2 dated 2026-12-20, not the older title in discovery indexes. The external teacher provides text; a local frozen self-teacher supplies probabilities. These are distinct access regimes within the same method.
- **Moving Away to Think More / TRA:** use the revised title and v2 dated 2026-12-18. Record the reversal mechanism under analysis rather than describing it as ordinary teacher matching.
- **Branch and Consolidate:** use v2 dated 2026-12-23, including its consolidation and refinement recipe. Error replay resamples student responses to stored questions; it is distinct from replaying frozen trajectories.
- **C-OPSD, VOPD, CD-OPD, Cox-OPD, and Recovery, Transfer and Forgetting:** use their latest available v2 records; retain the original first-submission dates.
- **AdaOPD (Prefix Replay) and OPSE:** first submitted on 2026-11-30 despite their 2612 identifiers. Dates were read from submission history rather than inferred from identifiers.
- **AdaOPD (Prefix Replay) and CARE-OPD:** distinguish student-generated current turns from stored interaction histories. Their hybrid replay regimes are not equivalent to fresh end-to-end online interaction at every update.
- **VOPD (Verifiable) and cOPD (Dual-Branch):** disambiguate their display names from existing similarly named methods; identifiers remain the deduplication key.
- **Recovery, Transfer and Forgetting:** retain the tested-setting qualifier. Its retention result does not override counterexamples or guarantee absence of forgetting for all teachers, objectives, or domains.

## Deferred and Excluded Leads

| Candidate or class | Decision |
| --- | --- |
| [JoyAI-Retail-VL](https://arxiv.org/abs/2612.16321), [LingSante-3.1-flash](https://arxiv.org/abs/2612.16318), [MiniMax-M4](https://arxiv.org/abs/2612.11484) | Deferred discovery leads. Their actual OPD method sections were not inspected in this pass; appearance in a resource list is insufficient to add a technical report. |
| [Off-Policy Hindsight Distillation](https://arxiv.org/abs/2612.08251) | Deferred adjacent work. Its source mechanism was not reviewed here; no strict-online classification is inferred from the title. |
| Already cataloged MetaOPD, SGUID, OPD Skills vs. Knowledge, and cross-tokenizer supervision analysis | Excluded as duplicate additions; existing identifiers and evidence remain. |
| Search mirrors, snippets, leaderboard claims, and release names without inspected primary evidence | Discovery only; not used to establish paper identity, dates, authors, or scientific claims. |

All canonical arXiv pages for the 34 included additions opened successfully during source review. Cited HTML method pages and the PR #2 official code link also opened successfully. Direct raw-GitHub retrieval failed once; authenticated GitHub API access supplied the discovery README instead. Unreviewed candidate links above are not claimed as source-verified.

## Validation

The catalog's standard-library validator checks duplicate identifiers, bilingual row shape and numeric parity, submission and revision cutoffs, audit versions, counts, local links, and anchors. Baseline validation checks every original identifier, heading, direction, placement, and relative order against the explicit cumulative manifest. A separate preservation comparison checks that all 114 pre-update paper rows remain unchanged. These structural checks complement the source and translation review; they do not establish experimental reproducibility.

```sh
python3 scripts/validate_catalog.py
python3 scripts/validate_catalog.py --baseline 70fe1f2 --additions docs/ADDITIONS_2026-10-10.json --as-of 2026-12-26
git diff --check
```
