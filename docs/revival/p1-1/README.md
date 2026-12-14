# P1.1 — Preservation and implementation reconciliation

Date: 2026-12-14. Status: **ISOLATED BASELINE / TARGETED SOURCE CHECKS COMPLETE / FULL RECONCILIATION OPEN**.

## Preservation

Baseline main commit `76bbdbb8473431687a215d549f6f0a5c4e9ea8bf`, tree `d2790502b49aaa16bfefa7d428fa9d963a942532`. Revival branch `opal-revival` was created at that exact commit. Main and all prior PR branches are untouched. No merge, force push, rebase, deletion, runtime approval or source repair is authorized by this inventory.

The accompanying repository inventory captures 118 pre-existing branches plus the revival branch and 114 PRs (91 merged, 19 closed without merge, 4 open). SHA pointers are provenance, not an independent complete backup. Retain branches and PRs; later create a verified local mirror/bundle with reachable historical refs before destructive operations. Open #100 (forest evidence), #109 (Pokédex), #113 (DAU2), #114 (stacked on #113) stay separate. Do not auto-merge.

Upstream comparison at P0: common ancestor 0fee7dc526f3220dc6a3b58986415446423f83de; pret main 518e4067ae03e4ebf92da7682b238d1e5be8cbd5; Opal 1210 ahead / 91 behind. Selective upstream review later, not a blind rebase.

## Directly executed remote-source checks

All reads are pinned to the preservation baseline. JSON evidence next to this document records expected and actual values.

| Check | Result | Boundary |
|---|---|---|
| Pass A 17 retypes | 17/17 match | Types only; stats/abilities captured, not all independently validated |
| C1 existing moves | 82/82 match | Only explicitly locked target fields, not complete effects/flags or runtime |
| C2.5 created moves | 22/22 match after semantic normalization | All IDs/names/type/class/power/accuracy/PP/contact; one raw difference for Scrap Guard: manifest null versus source 0, explicitly normalized by existing validate_created_moves.py |
| C2.5 distribution | 21/39 entries directly present in level-up data; 18 not present | 31 non-form entries (21 present, 10 absent), eight form entries (0 present locally); inheritance/egg/tutor/other access not ruled out |
| Species resource inventory | 502 entries at current, historical C3 and initial baseline; no historical names removed | Compared directory-entry SHAs; 456 changed vs historical C3, 485 vs initial baseline; these include graphics/data changes, not proof of semantic drift |

The raw Scrap Guard difference is NOT a defect: status move RANGE_USER, accuracy 0, manifest accuracy null, and existing validator uses m[k] or 0. Do not change it.

## Reconciliation register

- R-01 HIGH: Static Strike absent from Electabuzz, Electivire and Luxray natural tables despite explicit recipient manifest. Luxray's historical C3 snapshot 887c0d8a17104cebfab2d66b284b1ee7feae7f20 also has Discharge 56. Therefore do not attribute the omission to a later merge without evidence. The historical approved C3B3/C3B1 records need to be reconciled for exact levels.
- R-02 HIGH: Aura Burst absent from Toxicroak, Resonant Slash absent from Kricketune, Solar Petal absent from Cherrim. Historical C3 decisions explicitly describe natural role moves. Recover the latest approved levels and replace/insert semantics; do not guess.
- R-03 REVIEW: Riptide Rush absent from Crawdaunt/Huntail, Mind Strike absent from Medicham, Dread Wave absent from Shiftry. Determine whether manifest distribution was a final assignment or a candidate; verify alternative acquisition before changing.
- R-04 HIGH: Pollen Pulse, Earthen Bash and Scrap Guard absent in Plant/Sandy/Trash Wormadam level-up records respectively. Reconcile form-specific source and approved level-up authority.
- R-05 REVIEW: Spirit Wisp present on base Rotom (Lv8), absent in all five appliance form data tables. Inspect compiled learnset selection and form transitions before treating as a defect.
- R-06 HIGH: C3H validator checks only archived 225 operations + named corrections; created-move validator does not enforce positive named-recipient distribution. A green suite cannot by itself prove completeness of approved design.
- R-07 HIGH: Existing D8 Mystery Egg black-screen report remains unresolved in runtime evidence; historical proposed fix not yet verified.
- R-08 HIGH: Historical 33/33 static children pass is not a fresh run; recorded core runtime matrix 0/240; current main build workflow does not invoke complete core validator.
- R-09 HIGH: Historical melonDS workflow references old artifact/run; current main's October 12 build artifacts no longer returned. Fresh reproducible builds required.
- R-10 MEDIUM: STATUS, RECOVERY_INDEX and other legacy status notes conflict. Keep old evidence; reconcile status without rewriting historical facts.
- R-11 HIGH: Prior release blocker A-6 patch packaging unresolved; do not distribute full ROMs; build revision-specific patches against user-supplied legal base ROMs.
- R-12 REVIEW: Public fork contains historical donor assets; PR #113 reports removed donor-image excerpts in its branch but prior Git history remains. Audit asset provenance and release contents before distribution; do not delete/rewrite history during revival.

## Remaining reconciliation, in dependency order

1. Acquire full clone/mirror at exact baseline; retain PR refs and compare each merge's intended file/field ownership with later commits. Connector directory census is not exhaustive merge preservation.
2. Execute archived ledger decoder and compare all 225 postconditions and final corrections, then reconcile original approved Pass A/B/C decisions beyond those operations. Audit 493 species plus forms, positive/negative TM masks, all custom move distribution, and ordinary/legendary acquisition. Never reapply archived ledgers wholesale.
3. Run existing `python3 tools/overhaul/validate_overhaul.py --no-write` from full-history checkout, inspect any fail, record exact commit and logs. Compare existing subsystem manifests for breeding, economy, evolution, trainers, capture, events and postgame, and verify validators' coverage against canonical requirements. Do not claim historic reports as fresh results.
4. Reconcile visual ownership and runtime evidence by subsystem, including Bag/Pokédex/B1/B9 and donor research. Preserve open PR changes until reviewed. Keep no-test status distinct from pass.
5. P1.2 fresh dual-revision build/provenance; P1.3 mandatory master validation; P1.4 emulator automation; P1.5 D8 opening reproduction. Do not declare playability until runtime evidence.

## Limitations and decisions

No clone/build/emulator was available in this session: local GitHub DNS resolution failed, but the authorized GitHub connector supplied pinned sources. Two attempted oversized connector batches exceeded call limits; smaller batches succeeded and are the evidence committed here. No game source, assets, validators, existing docs or workflow files were changed. No missing recipient was silently assigned a level. This is a documentation and preservation PR, not full P1.1 signoff.
