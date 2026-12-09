# U.S. Military ASVAB MOS, Rating & AFSC Score Requirements Dataset (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25025913.svg)](https://doi.org/10.5281/zenodo.25025913) [![Kaggle Dataset](https://img.shields.io/badge/Kaggle-Open%20Dataset-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/gironagencycom/2026-us-military-asvab-afqt-and-517-mos-line-scores)

Open, structured CSV & JSON dataset of **517 enlisted military careers** across all six U.S. Armed Forces branches with qualifying ASVAB line score requirements, compiled from official recruiting manuals and branch career portals.

- **Interactive Job Finder (filter by your AFQT & line scores):** [asvabservices.com/asvab-jobs-by-score](https://asvabservices.com/asvab-jobs-by-score)
- **Free AFQT & Composite Line Score Calculator:** [asvabservices.com/asvab-score-calculator](https://asvabservices.com/asvab-score-calculator)
- **Free ASVAB Practice Tests & Subtest Guides:** [asvabservices.com/asvab-practice-test](https://asvabservices.com/asvab-practice-test)

## Branch Coverage (517 Total Careers)

| Branch | Jobs Indexed | With Published Score Minimum | Official Source | Interactive Filter |
|---|---:|---:|---|---|
| U.S. Army | 147 | 144 | [goarmy.com career listings (official Army recruiting site job feed)](https://www.goarmy.com/careers-and-jobs) | [Browse U.S. Army Jobs](https://asvabservices.com/asvab-jobs-by-score/army) |
| U.S. Marine Corps | 154 | 150 | [NAVMC 1200.1M, Military Occupational Specialties Manual](https://www.marines.mil/News/Publications/MCPEL/Electronic-Library-Display/Article/4429151/navmc-12001m/) | [Browse U.S. Marine Corps Jobs](https://asvabservices.com/asvab-jobs-by-score/marine-corps) |
| U.S. Navy | 90 | 89 | [MILPERSMAN 1306-618 rating list (MyNavy HR), updated 1 October 2026](https://www.mynavyhr.navy.mil/Career-Management/Career-Counseling/C-WAY/) | [Browse U.S. Navy Jobs](https://asvabservices.com/asvab-jobs-by-score/navy) |
| U.S. Air Force | 114 | 105 | [airforce.com enlisted career pages](https://www.airforce.com/careers) | [Browse U.S. Air Force Jobs](https://asvabservices.com/asvab-jobs-by-score/air-force) |
| U.S. Space Force | 7 | 7 | [spaceforce.com enlisted career pages](https://www.spaceforce.com/enlisted-careers) | [Browse U.S. Space Force Jobs](https://asvabservices.com/asvab-jobs-by-score/space-force) |
| U.S. Coast Guard | 5 | 5 | [Coast Guard Force Readiness Command "A" school pages](https://www.forcecom.uscg.mil/) | [Browse U.S. Coast Guard Jobs](https://asvabservices.com/asvab-jobs-by-score/coast-guard) |

## Files Included

- `asvab-jobs-517.csv` — Flat CSV with branch, MOS/AFSC/rating code, title, career field, qualifying line-score formulas, official source URL, and last-checked date.
- `asvab-jobs-517.json` — Structured JSON with branch metadata and full job records.

## Key ASVAB Composite Line Scores
- **Army:** GT (General Technical), CO (Combat), EL (Electronics), GM (General Maintenance), MM (Mechanical Maintenance), OF (Operators & Food), SC (Surveillance & Communications), ST (Skilled Technical), CL (Clerical), FA (Field Artillery).
- **Air Force / Space Force:** MAGE (Mechanical, Administrative, General, Electronics).
- **Marine Corps:** GT, EL, MM, CL.
- **Navy / Coast Guard:** Custom subtest sums (e.g., `VE + AR + MK + MC`).

## Citation & License
Released under **CC BY 4.0**. If you use this dataset in research, career counseling tools, or student guides, please link to [ASVAB Services](https://asvabservices.com/asvab-jobs-by-score).

*Independent educational dataset; not affiliated with the U.S. Department of Defense.*

## Permanent Archival Mirrors
- **CERN Zenodo DOI:** [https://doi.org/10.5281/zenodo.25025913](https://doi.org/10.5281/zenodo.25025913) ([Zenodo Record 25025913](https://zenodo.org/records/25025913))
- **Kaggle Open Dataset:** [https://www.kaggle.com/datasets/gironagencycom/2026-us-military-asvab-afqt-and-517-mos-line-scores](https://www.kaggle.com/datasets/gironagencycom/2026-us-military-asvab-afqt-and-517-mos-line-scores)
