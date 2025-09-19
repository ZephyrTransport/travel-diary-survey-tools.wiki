# Travel Survey Standardization: Workshop (Nuanced Summary)

**When/Where:** Tue, September 16, 2025 · 3:30–5:00 PM · Ski-U-Mah  
**Format:** 3 short talks → small-group discussions → report-backs  
**Moderator:** Brian Lee · **Facilitator:** Suzanne Childress  
> “Survey says: MN is the leading producer of Wild Rice!” (ice-breaker)

---

## Speakers & Subsessions
- **Julia Glickman (AASHTO)** — National perspective; AASHTO/CTPP role in standards & governance  
- **Dave Ory (WSP)** — San Diego example using a *data model* to validate & document a survey  
- **Flavia Tsang (Bay Area Metro)** — Cross-agency conversations; opportunities to co-develop a pipeline  
**Subsessions:**  
- *AASHTO CTPP Data and Standardization*  
- *Using a Data Model to Validate and Document a Travel Behavior Survey*  
- *A Multi-Agency Initiative to Co-Develop a Pipeline from Survey to Model*  

---

## What “Standardization” Meant (and How It Differs from Harmonization)
- **Standardization =** Common schemas, definitions, and procedures that multiple agencies adopt (uniformity).  
- **Harmonization =** Translating/aligning diverse local structures to a shared “pivot” or interchange format (flexibility + comparability).  
**Nuance:** Many participants prefer **“standardize the core, harmonize the rest.”** Example: fix a common exchange schema + validation rules, but allow local question sets and instruments.

---

## Scope Candidates (and Where Views Diverged)
### High-Value Targets (broad agreement)
- **Unified exchange schema** (core entities: persons/households, trips, activities, modes, weights, metadata/provenance)  
- **Preparation for model estimation** (cleaned, typed, aggregated features; codified variable recipes)  
- **Summarization/QC tooling** (repeatable dashboards, edit checks, data dictionaries)  
- **Data QA/QC and cleaning workflows** (documented rules, open test fixtures)

### Specific Topics Raised
- **Weighting**  
  - “Weighting is going public” → appetite to open methods and code.  
  - Pain point: *“Weighting takes too long for decision makers.”*  
  - Tension: uniform weighting framework vs. local policy constraints.

- **Trip linking / mode classification / imputation**  
  - Seen as **high benefit** to standardize shared logic + test datasets.  
  - Some said **imputation is ‘low cost’** (mature methods exist); others flagged risk of *over-generalization* across regions.

- **Unified schema: cheap or costly?**  
  - One camp: **low cost / high value** to start with “least common denominator.”  
  - Another camp: **highest cost** due to governance, compliance, change management, and downstream impacts.

- **Customizable tools**  
  - Desire for *“standard interfaces + reference implementations”* rather than one-size-fits-all apps.

- **ActivitySim alignment**  
  - Many see **clear alignment** (shared governance model; pipeline from survey→model).  
  - Caution: **don’t conflate** modeling framework governance with **survey workflow** governance; needs a survey-first charter.

- **Classification controversies**  
  - Example shorthand (**“ROOMMATEGATE”**): illustrates why **shared definitions & code lists** matter (household roles, relationships, group quarters, etc.).

---

## Where Time Is Actually Spent (Consensus Pain Points)
- **Data cleaning** · **Data wrangling/analysis** · **Project management**  
- **Instrument & question development/maintenance**  
**Implication:** Early standards should **shrink these time sinks** with reusable checks, docs, and scaffolding.

---

## Benefits vs. Downsides (With Realistic Trade-offs)
| Anticipated Benefits | Practical Downsides / Risks |
|---|---|
| Less duplication; reusability across agencies | Up-front investment; ongoing governance overhead |
| Combine & compare across time/space (meta-analysis) | Differences in priorities may block consensus |
| Faster path from raw survey → model-ready | Possible **loss of creativity** if over-standardized |
| Open science & replicability; easier vendor onboarding | Risk of “lowest common denominator” designs |

---

## Governance, Funding, and Who Holds the Keys
- **Pooled funding** strongly supported; questions about *who can accept/manage funds*.  
  - Candidates discussed: **AMPO**, **AASHTO**, **Zephyr**.  
- **Governance needs:**  
  - Representative steering committee (state/regional/local agencies, researchers, vendors).  
  - **Clear change procedures** (e.g., versioned schema; proposal → review → vote → release).  
  - **Equality of voice vs. equality of dollars**—unresolved.  
- **Annual workshop** favored (rhythm for releases, training, and cross-pollination).

---

## Proposed Path (Phased & Iterative)
1. **Define the Core (MVP)**  
   - Publish **v0.1 “pivot” schema** + **reference validators** (CLI + CI snippets).  
   - Ship **starter packages**: data dictionary template, code lists (modes/activities/roles), conformance tests.  
2. **Open Methods & Kits**  
   - Reference implementations for **weighting, trip linking, imputation, mode classification**.  
   - Include **sample datasets + unit tests** to benchmark methods.  
3. **Survey→Model Pipeline**  
   - Document a **reference transformation layer** for **model-prep** (feature recipes, derived vars).  
   - Provide **summarization dashboards** for QC & reporting.  
4. **Govern / Iterate**  
   - Versioned releases (e.g., **0.1/0.2/1.0**), public changelog, deprecation policy.  
   - **Vendor & consultant onboarding** guide; procurement-ready language.  
5. **Scale & Sustain**  
   - Pooled funding + hosted artifacts (schema registry, test corpora).  
   - Annual workshop; publish case studies and interoperability results.

---

## Early Success Metrics (to keep the effort grounded)
- ≥3 agencies publish data **conforming to v0.1** within 6–12 months.  
- **Time-to-model-ready** reduced by ≥25% on a pilot.  
- **Inter-regional comparison** completed using two distinct surveys with minimal ad-hoc mapping.  
- ≥1 vendor releases a **conformant export** or **validation plug-in**.

---

## Open Questions (capturing the conflicts)
- **Schema effort**: “low cost, high value” vs. “highest cost” — how do we right-size v0.1?  
- **Harmonize vs. standardize** boundaries: what *must* be uniform vs. where do we allow local flexibility?  
- **Governance representation**: equal seats, weighted by contribution, or hybrid?  
- **Change process for instruments**: who approves question set updates, and how are legacy datasets handled?  
- **ActivitySim tie-in**: separate survey WG under a shared umbrella, or fully independent governance?  
- **Legal/IP**: licensing for schemas, code, and vendor contributions.

---

## Concrete Next Steps (proposed)
- [ ] Stand up a **draft schema repo** (with issues template and CONTRIBUTING.md).  
- [ ] Form a **provisional steering group** (AMPO/AASHTO/Zephyr + agencies + vendors).  
- [ ] Publish **v0.1 scope** (entities, code lists, minimal required fields) + **validation rules**.  
- [ ] Release **reference implementations** for ≥2 methods (e.g., weighting + trip linking) with tests.  
- [ ] Plan an **Annual Standards Workshop** (agenda: release review, training, roadmap).  
- [ ] Draft **pooled funding MOU** and fiscal host decision memo.

---

## Notes Snapshot (verbatim-ish highlights preserved)
- Standardization **vs** harmonization; **“standardize the core.”**  
- **Start on schema?** Low cost/high value *to some*; **highest cost** *to others*.  
- **Weighting is going public**; decision-makers need faster turnaround.  
- **Pooled funding**; potential hosts: **AMPO, AASHTO, Zephyr**.  
- **Customizable tools** preferred; standard interfaces + test suites.  
- **Large time sinks:** data cleaning, analysis, PM, wrangling, instrument maintenance.  
- **High-benefit** to standardize: data cleaning, mode classification, imputation; unified schema; model-prep.  
- **Wins:** combine across time/space; QA/QC; summarization; shared tooling.  
- **Challenges:** different modes/use cases, disagreement on approach, governance.  
- **Governance needs:** equal funding? change procedure for questions.  
- **Way forward:** implement some standards → design tools → refine → repeat.  
- **ActivitySim** seen as aligned; *borrow ideas, but mind scope.*  
- **Downsides:** high investment, consensus work, potential creativity loss.  
- **Catch-phrase:** *Harmonize where needed; standardize where it counts.*

---
