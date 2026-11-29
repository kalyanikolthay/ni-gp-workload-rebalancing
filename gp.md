# Reducing Work Burden on Northern Ireland's GP Practices

**First Place, Data for Good Hackathon 2026, Queen's University Belfast**

Team: Kalyani Sanjay Kolthay (team lead and lead presenter), Ria Goel, Benjamin Gracey, Srabasti Barai and Tanmay Gupta

## Overview

The number of GP practices in Northern Ireland has fallen by 11% over the past decade, while patient lists have continued to grow. The pressure is not shared equally. Practices in the most deprived areas carry the heaviest disease burden and the largest patient lists, and they have the greatest difficulty meeting their Quality and Outcomes Framework (QOF) targets.

Our team analysed data for all 312 GP practices across Northern Ireland's five Health and Social Care Trusts and proposed a way to redistribute patients more fairly using the resources that already exist.

## The Problem

- **Declining capacity:** GP practice numbers have fallen by 11% in a decade, and the remaining practices absorb the shortfall without additional resources
- **Unequal distribution:** high-deprivation practices carry both larger lists and sicker patients, while some practices have spare capacity
- **QOF underperformance:** overloaded practices are more likely to miss clinical quality targets, leaving chronic conditions poorly managed

## Data

- 312 GP practices across the five Health and Social Care Trusts
- Prevalence of 12 chronic conditions per practice, measured per 1,000 registered patients
- Practice list sizes, deprivation measures and QOF achievement
- Source: provided by Queen's University Belfast for the hackathon (not included in this repository)

## Approach

### 1. Exploratory analysis
We analysed disease burden by condition, Trust and practice to identify where pressure is concentrated.

### 2. Dynamic Markov reallocation model
We built a Markov model to find the best redistribution of patients from over-capacity practices to nearby practices with spare capacity.

### 3. Rebalancing dashboard
We built an interactive browser-based dashboard for commissioners, demonstrated live during the final presentation. It allowed users to:
- see over-capacity practices flagged in red
- rank nearby practices by their capacity to absorb patients
- filter by Health and Social Care Trust
- select any over-capacity practice and simulate a reallocation plan
- estimate the reduction in excess workload after reallocation

## Key Findings

- **Hypertension dominates disease burden** at 143.5 cases per 1,000 patients, nearly twice the rate of asthma (65) and diabetes (56.3)
- **Burden varies significantly between Trusts:** South Eastern had the highest median multimorbidity, Southern the lowest, and Belfast the widest variation between practices, reflecting inequality within the Trust
- **Some conditions show geographic gaps:** hypertension was uniformly high across all Trusts, while asthma and diabetes rates varied between them
- **The rebalancing model** flagged 47 practices as over capacity and 89 with capacity to absorb patients, identifying 12,431 patients who could be reassigned
- **A priority list** of the 20 practices with the highest multimorbidity burden was produced for targeted intervention

## Recommendations

1. **Patient reallocation:** use the Markov model and dashboard to redistribute patients from over-capacity practices to nearby practices with spare capacity
2. **Mobile treatment zones:** deploy community nurse practitioners to the highest-burden areas, operating from existing community spaces such as libraries and community centres. These would focus on hypertension monitoring, asthma reviews and diabetes checks, which do not require a GP and so reduce demand on overloaded practices
3. **Patient-facing app:** a digital tool showing practice capacity and waiting times, helping patients make informed registration decisions. Deprivation-aware recommendations would include transport links for patients in deprived areas

## My Role

I led the team and was the lead presenter for the final pitch, which won first place.

## Repository Contents

```
├── presentation/
│   └── NI_GP_Hackathon_Final_Presentation.pdf
└── README.md
```

The analysis code and dashboard were built during the hackathon and are not included in this repository.

## Tools

R

## Author

**Kalyani Kolthay**
MSc Business Analytics (Distinction), Queen's University Belfast
[LinkedIn](https://www.linkedin.com/in/kalyani-sanjay-kolthay)
