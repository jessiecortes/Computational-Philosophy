# Experiment registry

Initial evidence audit 2026-12-23. These are reported findings, not independent reproductions. Source links point to current default branch; immutable commit IDs still need recording. No missing result is inferred.

| Experiment | Source | Reported finding | Decision |
|---|---|---|---|
| paradigm-engine/EXP-000 | [record](https://github.com/jessiecortes/paradigm-engine/blob/main/research/EXP-000.md) | Combined AUC .800 vs market .933; 8 synthetic cases | Retain smoke test; external historical benchmark |
| stanford-disunity/SDA001 | [record](https://github.com/jessiecortes/stanford-disunity/blob/main/results/sda001-seed42.json) | Loss .10748 vs always-test .093; lower acquisition cost | Cost frontier only; no superiority |
| epistemic-engine/E001–E004 | [record](https://github.com/jessiecortes/epistemic-engine/blob/main/README.md) | Adaptive ties information gain E001; E002/E003 fail; E004 pruning slower | Freeze broad superiority claim |
| epistemic-engine/E012–E014 | [record](https://github.com/jessiecortes/epistemic-engine/blob/main/RESEARCH_LOG.md) | Active intervention improves closed-set utility; E013 open-set 14/40 vs passive 27/40 | Prioritize open-set failure |
| tuning-the-cave/E018b–E025 | [record](https://github.com/jessiecortes/tuning-the-cave/blob/main/README.md) | E018b ties standard information gain; E021–E024 fail overall; E025 partial pilots only | Finish frozen E025 or stop |
| sovereign-intelligence/S005–S008 | [record](https://github.com/jessiecortes/sovereign-intelligence/blob/main/README.md) | S005 false-clear 35/2049 vs light-only 1/2049; S006 invalid calibration; S007 dependence issue; S008 ties conventional | Preserve failures; separate engineering ownership |
| philosophical-algorithms/W-STR E004–E006 | [record](https://github.com/jessiecortes/philosophical-algorithms/blob/main/README.md) | Reported acceleration failures | Freeze speedup |
| capital-agency-lab/CA-001 | [record](https://github.com/jessiecortes/capital-agency-lab/blob/main/results/README.md) | Synthetic protocol; no numerical artifact inspected | Await raw results |
| human-core-research/HC-002 | [record](https://github.com/jessiecortes/human-core-research/blob/main/README.md) | Synthetic measurement pilot described | Await raw results |
| deformance-engine/DEF-001 | [record](https://github.com/jessiecortes/deformance-engine/blob/main/README.md) | Protocol only per README | Await experiment |
| academic-research-framework/EXP001 | [record](https://github.com/jessiecortes/academic-research-framework/blob/main/README.md) | README reports no execution; may be stale | Locate newer artifacts |
