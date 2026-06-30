# Deloitte-Data-Analytics-Forage
# Deloitte Australia Data Analytics Job Simulation
**Platform:** Forage | **Completed:** June 2026  
**Certificate:** [View Certificate](https://www.theforage.com/completion-certificates/9PBTqmSxAf6zZTseP/io9DzWKe3PTsiS6GG_9PBTqmSxAf6zZTseP_6a3d65d95cb0fd800a845729_1782804752018_completion_certificate.pdf)

---

## Overview
Acted as a Data Analyst at Deloitte Australia to solve two 
real-world business problems for Daikibo Industrials — 
a global manufacturing company.

---

## Task 1 — Machine Downtime Analysis (Tableau)
**Business Question:** Which factory had the most machine 
downtime? Which machines broke most often?

**Approach:**
- Imported telemetry JSON data (160,704 records) into Tableau
- Created calculated field: IF Status = "unhealthy" THEN 10 ELSE 0
- Built interactive dashboard with factory-level filter

**Key Findings:**
- Daikibo-Factory-Seiko → highest downtime (480 mins)
- LaserWelder & LaserCutter → most problematic machines
- Seiko Section-4 → caused 100% of factory downtime
- Asia accounts for 97% of total downtime

**Tools:** Tableau Public

---

## Task 2 — Gender Pay Equality (Excel)
**Business Question:** Are salaries fair across job roles 
and factory locations?

**Approach:**
- Classified 37 job roles using Excel nested IF formula
- `=IF(ABS(C2)>20,"Highly Discriminative",IF(ABS(C2)>10,"Unfair","Fair"))`

| Class | Criteria |
|---|---|
| Fair | Score within ±10 |
| Unfair | Score between ±10 and ±20 |
| Highly Discriminative | Score beyond ±20 |

**Tools:** Microsoft Excel

---

## Dashboard Preview
![Dashboard](C:\Users\shagu\Desktop\daikibo-telemetry-data.json)

---
