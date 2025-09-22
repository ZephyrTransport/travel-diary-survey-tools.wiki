# Travel Survey Standardization: Workshop 

**When/Where:** Tue, September 16, 2025 · 3:30–5:00 PM · Ski-U-Mah  
**Format:** 3 short talks → small-group discussions → report-backs  
**Moderator:** Brian Lee · **Facilitator:** Suzanne Childress  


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
  - “Weighting going public” → appetite to open methods and code.  
  - Pain point: *“Weighting takes too long for decision makers.”*  
 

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
| Faster path from raw survey → model-ready |
| Open science & replicability; easier vendor onboarding |  |

---

## Governance, Funding, and Who Holds the Keys
- **Pooled funding** strongly supported; questions about *who can accept/manage funds*.  
  - Candidates discussed: **AMPO**, **AASHTO**, **Zephyr**.  
- **Governance needs:**  
  - Representative steering committee (state/regional/local agencies, researchers, vendors).  
  - **Clear change procedures** (e.g., versioned schema; proposal → review → vote → release).  

- **Annual workshop** favored (rhythm for releases, training, and cross-pollination).

---

## Notes Snapshot (verbatim-ish highlights preserved)
- Standardization **vs** harmonization; **“standardize the core.”**  
- **Start on schema?** Low cost/high value *to some*; **highest cost** *to others*.  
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
