# PMBOK® Guide (7th Edition) — Cost Management: Complete Study Guide
 
---
 
## TABLE OF CONTENTS
 
1. [Cost Management Plan](#1-cost-management-plan)
2. [Estimating](#2-estimating)
3. [Budget & Cost Baseline](#3-budget--cost-baseline)
4. [Reserves: Contingency & Management](#4-reserves-contingency--management)
5. [Earned Value Management (EVM)](#5-earned-value-management-evm)
6. [EVM Formulas & Cheat Sheet](#6-evm-formulas--cheat-sheet)
7. [Cost Forecasting](#7-cost-forecasting)
8. [Cost of Quality (COQ)](#8-cost-of-quality-coq)
9. [Contract Types & Cost Implications](#9-contract-types--cost-implications)
10. [Business Value Metrics (Financial)](#10-business-value-metrics-financial)
11. [Resource Cost Measures](#11-resource-cost-measures)
12. [Key Glossary — Cost Terms](#12-key-glossary--cost-terms)
13. [Common Acronyms](#13-common-acronyms)
---
 
## 1. Cost Management Plan
 
> *Definition:* A component of the project or program management plan that describes *how costs will be planned, structured, and controlled.*
 
The Cost Management Plan is a subsidiary plan within the overall Project Management Plan. It sets the framework for:
- How cost estimates will be developed
- How the budget will be established
- How cost performance will be measured and reported
- How cost variances will be managed
---
 
## 2. Estimating
 
### 2.1 What Is an Estimate?
An estimate is a *quantitative assessment of the likely amount or outcome* of a variable, such as project costs, resources, effort, or duration.
 
### 2.2 Key Properties of Estimates
 
| Property | Description |
|----------|-------------|
| *Range* | Broad at start (e.g., –25% to +75%), narrows as the project matures (e.g., –5% to +10%) |
| *Accuracy* | Correctness of an estimate; linked to range — lower accuracy = larger range |
| *Precision* | Degree of exactness (e.g., "2 days" is more precise than "sometime this week") |
| *Confidence* | Increases with experience; low for new/evolving technology |
 
### 2.3 Types of Estimates
 
#### Deterministic vs. Probabilistic
- *Deterministic (Point Estimate):* Single number — e.g., 36 months.
- *Probabilistic:* A range + associated probabilities. Developed by:
  - Weighted average of multiple likely outcomes
  - Computer simulation (Monte Carlo)
  - Expressed as: point estimate + range + confidence level + probability distribution
#### Absolute vs. Relative
- *Absolute:* Specific numbers (e.g., 120 hours)
- *Relative:* Comparison-based (e.g., story points, planning poker)
### 2.4 Estimating Methods
 
| Method | Description |
|--------|-------------|
| *Analogous Estimating* | Uses historical data from a similar activity or project. Fast but less accurate. |
| *Parametric Estimating* | Uses an algorithm + historical data + project parameters to calculate cost or duration. |
| *Bottom-Up Estimating* | Estimates individual work packages and rolls them up. Most accurate, most time-consuming. |
| *Multipoint Estimating (Three-Point / PERT)* | Average of Optimistic, Pessimistic, and Most Likely estimates. Used when there is uncertainty. Formula: *(O + 4M + P) / 6* |
| *Single-Point Estimating* | One best-guess value. Simple but ignores uncertainty. |
| *Relative Estimating* | Comparison against similar work (e.g., story points, T-shirt sizing). |
| *Affinity Grouping* | Classifying items into similar categories (e.g., T-shirt sizing, Fibonacci numbers). |
| *Function Point* | Estimate of business functionality in an information system. Used in software projects. |
| *Story Point Estimating* | Abstract relative effort points for user stories considering complexity, risk, and effort. |
| *Wideband Delphi* | Multiple rounds of individual expert estimates + team discussion until consensus. Planning poker is a variant. |
| *Flow-Based Estimating* | Uses cycle time and throughput to estimate completion of a quantity of work. |
 
### 2.5 Adjusting Estimates for Uncertainty
- Key dates or budget estimates may be adjusted based on simulation results.
- Contingency time or funds may be added based on the range of uncertainty.
---
 
## 3. Budget & Cost Baseline
 
### 3.1 Budget Build-Up
 

Work Cost Estimates
        ↓
  + Contingency Reserve
        ↓
   = Cost Baseline
        ↓
  + Management Reserve
        ↓
   = Project Budget

 
### 3.2 Cost Baseline
- *Definition:* The approved version of the *time-phased* project budget, *excluding management reserves*.
- Can only be changed through *formal change control procedures*.
- Used as the basis for comparison to actual results.
- Often allocated across the project schedule to reflect when costs will be incurred.
- Enables project managers to balance funds approved in a specific budget period with scheduled work.
### 3.3 Project Budget
- Evolves from agreed estimates for the project.
- Includes the cost baseline + management reserve.
---
 
## 4. Reserves: Contingency & Management
 
| Type | Purpose | Who Manages |
|------|---------|-------------|
| *Contingency Reserve* | For *known risks* with active response strategies — "known unknowns." Included in the *cost baseline*. | Project Manager |
| *Management Reserve* | For *unexpected activities* related to in-scope work — "unknown unknowns." *NOT* part of the cost baseline. | Project, Sponsor, Product Owner, or PMO (per org policy) |
 
> *Key rule:* Contingency Reserve is IN the cost baseline. Management Reserve is OUTSIDE the cost baseline but inside the project budget.
 
---
 
## 5. Earned Value Management (EVM)
 
### 5.1 What Is EVM?
Earned Value Analysis (EVA) is an analysis method that uses a set of measures associated with *scope, schedule, and cost* to determine the *cost and schedule performance* of a project.
 
### 5.2 Core EVM Values
 
| Term | Symbol | Definition |
|------|--------|------------|
| *Planned Value* | PV | The authorized budget assigned to scheduled work. Also called Budgeted Cost of Work Scheduled (BCWS). |
| *Earned Value* | EV | The measure of work *performed*, expressed in terms of the budget authorized for that work. Also called Budgeted Cost of Work Performed (BCWP). |
| *Actual Cost* | AC | The realized cost incurred for the work performed. Also called Actual Cost of Work Performed (ACWP). |
| *Budget at Completion* | BAC | The total authorized budget for the project. |
 
### 5.3 Performance Indices
 
| Index | Formula | Meaning |
|-------|---------|---------|
| *Cost Performance Index (CPI)* | EV / AC | Measures cost efficiency. CPI > 1 = under budget; CPI < 1 = over budget. |
| *Schedule Performance Index (SPI)* | EV / PV | Measures schedule efficiency. SPI > 1 = ahead of schedule; SPI < 1 = behind schedule. |
 
### 5.4 Variance Measures
 
| Variance | Formula | Meaning |
|----------|---------|---------|
| *Cost Variance (CV)* | EV – AC | Positive = under budget; Negative = over budget. |
| *Schedule Variance (SV)* | EV – PV | Positive = ahead of schedule; Negative = behind schedule. |
 
> *EVM is predominantly used in predictive (waterfall) environments*, though it may be applied to some deliverables in large adaptive projects.
 
---
 
## 6. EVM Formulas — Cheat Sheet
 

─────────────────────────────────────────────────────
  BASIC VALUES
  PV  = Planned Value (budgeted cost of planned work)
  EV  = Earned Value (budgeted cost of work done)
  AC  = Actual Cost (real cost of work done)
  BAC = Budget at Completion (total project budget)
 
  VARIANCES
  CV  = EV – AC         (positive = under budget)
  SV  = EV – PV         (positive = ahead of schedule)
 
  PERFORMANCE INDICES
  CPI = EV / AC         (>1 = efficient, <1 = inefficient)
  SPI = EV / PV         (>1 = ahead, <1 = behind)
 
  FORECASTING
  ETC = (BAC – EV) / CPI          (Estimate to Complete)
  EAC = BAC / CPI                  (Estimate at Completion)
  VAC = BAC – EAC                  (Variance at Completion)
  TCPI = (BAC – EV) / (BAC – AC)  (To-Complete Performance Index)
─────────────────────────────────────────────────────

 
---
 
## 7. Cost Forecasting
 
### 7.1 Estimate to Complete (ETC)
- *Definition:* The expected cost to *finish all remaining* project work.
- *Formula (assuming past performance continues):*
  > ETC = (BAC – EV) / CPI
### 7.2 Estimate at Completion (EAC)
- *Definition:* The expected *total cost* of completing all work (actual costs to date + ETC).
- *Formula (assuming past performance continues):*
  > EAC = BAC / CPI
- Other calculation methods exist (see The Standard for Earned Value Management).
### 7.3 Variance at Completion (VAC)
- *Definition:* Forecasts the amount of *budget surplus or deficit* at project end.
- *Formula:*
  > VAC = BAC – EAC
- Positive = under budget at completion; Negative = over budget.
### 7.4 To-Complete Performance Index (TCPI)
- *Definition:* The cost performance that *must be achieved* on remaining work to meet a management goal (BAC or EAC).
- *Formula (to meet BAC):*
  > TCPI = (BAC – EV) / (BAC – AC)
- Expressed as a ratio of cost to finish remaining work to remaining budget.
- TCPI > 1 means you need to be more efficient than you have been.
### 7.5 Other Forecasting Methods
 
| Method | Description |
|--------|-------------|
| *Regression Analysis* | Examines input variables vs. output results to develop a mathematical relationship for forecasting. |
| *Throughput Analysis* | Assesses items completed in a fixed time frame; uses velocity, story points, and burn rates to estimate completion and update cost estimates. |
 
---
 
## 8. Cost of Quality (COQ)
 
### 8.1 Definition
The cost of quality includes *all costs incurred over the life of the product* in:
- *Preventing* nonconformance to requirements
- *Appraising* conformance to requirements
- *Failures* to meet requirements
### 8.2 Four COQ Categories
 
| Category | Type | Description | Examples |
|----------|------|-------------|----------|
| *Prevention* | Cost of Conformance | Costs to keep defects OUT of the product. Planned and incurred before operations. | Requirements specs, quality planning, QA activities, training programs |
| *Appraisal* | Cost of Conformance | Costs to determine the *degree of conformance* to quality requirements. | Verification, quality audits, supplier ratings/assessments |
| *Internal Failure* | Cost of Non-Conformance | Costs when defects are found *before* the customer receives the product. | Waste, scrap, rework/rectification, failure analysis |
| *External Failure* | Cost of Non-Conformance | Costs when defects are found *after* the customer has the product. | Repairs/servicing, warranty claims, customer complaints, product returns |
 
> *Goal of COQ:* Find the right balance between investing in prevention/appraisal to avoid the (more expensive) failure costs.
 
---
 
## 9. Contract Types & Cost Implications
 
### 9.1 Fixed-Price Contracts
> Involves setting a *fixed price* for a well-defined product, service, or result. Cost risk lies primarily with the *seller*.
 
| Sub-Type | Abbr. | Description |
|----------|-------|-------------|
| Firm Fixed Price | FFP | Seller delivers at an agreed price. Most common. |
| Fixed Price Incentive Fee | FPIF | Fixed price + incentive for meeting performance targets. |
| Fixed Price with Economic Price Adjustment | FP-EPA | Allows price adjustments based on predefined conditions (e.g., inflation). |
 
### 9.2 Cost-Reimbursable Contracts
> Buyer pays *actual costs* plus a fee (profit). Used when scope is *not well-defined* or subject to frequent change. Cost risk lies primarily with the *buyer*.
 
| Sub-Type | Abbr. | Description |
|----------|-------|-------------|
| Cost Plus Award Fee | CPAF | Actual costs + award fee based on seller performance. |
| Cost Plus Fixed Fee | CPFF | Actual costs + a fixed fee (profit). Fee does not change with actual cost. |
| Cost Plus Incentive Fee | CPIF | Actual costs + profit if defined performance criteria are met. |
 
### 9.3 Hybrid / Other Contract Types
 
| Type | Abbr. | Description |
|------|-------|-------------|
| Time and Materials | T&M | Fixed rate per hour/unit, but no precise statement of work. Used for staff augmentation, subject matter experts. |
| Indefinite Delivery Indefinite Quantity | IDIQ | Indefinite quantity of goods/services within stated lower/upper limits over a fixed period. Common for IT, architecture, engineering engagements. |
| Memorandum of Understanding | MOU | Agreement defining intentions between parties. |
| Service Level Agreement | SLA | Agreement specifying service levels between parties. |
 
---
 
## 10. Business Value Metrics (Financial)
 
These metrics measure the *financial business value* of the project, ensuring alignment to the business case and benefits realization plans.
 
| Metric | Description |
|--------|-------------|
| *Cost-Benefit Ratio* | Present value of investment benefits divided by initial costs. If ratio > 1.0, costs exceed benefits (don't do the project unless regulatory/social reasons exist). |
| *Benefit-Cost Ratio (BCR)* | Benefits in numerator, costs in denominator. BCR > 1.0 = project should be considered. |
| *Return on Investment (ROI)* | Financial return compared to cost. Usually developed before starting the project; tracked throughout to decide if investment continues. |
| *Net Present Value (NPV)* | Difference between present value of capital inflows and outflows over time. Developed when deciding to undertake a project. Higher NPV = better value. |
| *Planned vs. Actual Benefits Delivery* | Measures benefits delivered vs. business case forecast; can justify continuation or cancellation of the project. |
 
---
 
## 11. Resource Cost Measures
 
Resource variances frequently lead to cost variances. Two key evaluation dimensions:
 
| Measure | Description |
|---------|-------------|
| *Price Variance* | Actual cost of resources minus estimated cost |
| *Usage Variance* | Actual usage of resources minus planned usage |
 
### Common Resource Cost Metrics:
- *Planned vs. Actual Resource Utilization:* Checks if resources are being used as estimated.
- *Planned vs. Actual Resource Cost (Burn Rate):* Compares actual labor/resource cost to estimated cost.
---
 
## 12. Key Glossary — Cost Terms
 
| Term | Definition |
|------|------------|
| *Actual Cost (AC)* | Realized cost incurred for work performed on an activity or project. |
| *Budget at Completion (BAC)* | The total authorized budget for the project. |
| *Cost Baseline* | Approved, time-phased project budget, *excluding management reserves*. Changed only through formal change control. |
| *Cost Management Plan* | Describes how costs will be planned, structured, and controlled. |
| *Cost of Quality (COQ)* | All costs over the product life incurred in preventing nonconformance, appraising conformance, and dealing with failures. |
| *Cost Performance Index (CPI)* | EV / AC. Measure of cost efficiency of budgeted resources. |
| *Cost Variance (CV)* | EV – AC. Amount of budget deficit (negative) or surplus (positive). |
| *Cost Plus Award Fee (CPAF)* | Actual costs + award fee representing seller profit. |
| *Cost Plus Fixed Fee (CPFF)* | Actual allowable costs + fixed profit (fee). |
| *Cost Plus Incentive Fee (CPIF)* | Actual allowable costs + profit if performance criteria are met. |
| *Cost-Reimbursable Contract* | Buyer pays seller's actual costs + fee (seller's profit). |
| *Contingency Reserve* | Time or money allocated for *known risks* with active response strategies. Included in cost baseline. |
| *Crashing* | Schedule compression method: shortens duration for the least incremental cost by adding resources. |
| *Earned Value (EV)* | Measure of work performed in terms of the budget authorized for that work. |
| *Earned Value Analysis (EVA)* | Uses scope, schedule, and cost measures to determine cost and schedule performance. |
| *Estimate* | Quantitative assessment of likely cost, effort, resources, or duration. |
| *Estimate at Completion (EAC)* | Expected total cost of completing all work = Actual cost to date + Estimate to Complete. |
| *Estimate to Complete (ETC)* | Expected cost to finish all remaining project work. |
| *Expected Monetary Value (EMV)* | Estimated value of an outcome expressed in monetary terms. Used in risk quantification. |
| *Management Reserve* | Budget set aside for unexpected in-scope activities. *NOT* in the cost baseline. |
| *Planned Value (PV)* | Authorized budget assigned to scheduled work. |
| *Schedule Performance Index (SPI)* | EV / PV. Measure of schedule efficiency. |
| *Schedule Variance (SV)* | EV – PV. Positive = ahead of schedule. |
| *To-Complete Performance Index (TCPI)* | Cost performance required to meet a management goal; ratio of remaining work cost to remaining budget. |
| *Variance at Completion (VAC)* | BAC – EAC. Forecasted budget surplus (positive) or deficit (negative). |
 
---
 
## 13. Common Acronyms
 
| Acronym | Full Form |
|---------|-----------|
| AC | Actual Cost |
| BAC | Budget at Completion |
| COQ | Cost of Quality |
| CPAF | Cost Plus Award Fee |
| CPFF | Cost Plus Fixed Fee |
| CPIF | Cost Plus Incentive Fee |
| CPI | Cost Performance Index |
| CV | Cost Variance |
| EAC | Estimate at Completion |
| EMV | Expected Monetary Value |
| ETC | Estimate to Complete |
| EV | Earned Value |
| EVA | Earned Value Analysis |
| EVM | Earned Value Management |
| FFP | Firm Fixed Price |
| FP-EPA | Fixed Price with Economic Price Adjustment |
| FPIF | Fixed Price Incentive Fee |
| IDIQ | Indefinite Delivery Indefinite Quantity |
| NPV | Net Present Value |
| PV | Planned Value |
| ROI | Return on Investment |
| SPI | Schedule Performance Index |
| SV | Schedule Variance |
| T&M | Time and Materials |
| TCPI | To-Complete Performance Index |
| VAC | Variance at Completion |
 
---
 
## Quick Summary: EVM Interpretation Guide
 
| Scenario | CPI | SPI | Meaning |
|----------|-----|-----|---------|
| On budget, on schedule | = 1.0 | = 1.0 | Project is perfectly on track |
| Under budget, ahead of schedule | > 1.0 | > 1.0 | Best case |
| Over budget, behind schedule | < 1.0 | < 1.0 | Worst case — take corrective action |
| Under budget, behind schedule | > 1.0 | < 1.0 | Spending less but doing less work |
| Over budget, ahead of schedule | < 1.0 | > 1.0 | Doing more work but spending more |
 
---
 
Extracted from: PMBOK® Guide – Seventh Edition, Project Management Institute (2021)
