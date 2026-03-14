# Repatha (Evolocumab) New Starts and LDL-C Target Achievement SPC Analytics

## Project Overview

I conducted real-world evidence (RWE) surveillance of Repatha uptake and efficacy across Amgen Canada's Medical Affairs territories following the FOURIER trial publication and Ontario Drug Benefit (ODB) PCSK9 inhibitor listing. This project tracked both new patient initiation patterns and lipid control outcomes in high-risk ASCVD and familial hypercholesterolaemia (FH) populations over a 24-month observation period.

## Methods and Data Sources

I implemented Statistical Process Control (SPC) monitoring using two complementary charts. An XmR control chart tracked monthly new starts (X-bar=184.2 new starts/month) to identify significant shifts in prescribing adoption. A p-chart monitored LDL-C target achievement (<1.8 mmol/L) at 12 weeks post-initiation (p-bar=68.4%, n=400 evaluable patients) to assess real-world efficacy against trial benchmarks.

Data sources included IQVIA Canadian cardiovascular claims, provincial lipid clinic registries, and ODB pharmacy dispensing records. I processed and analysed this data using Python, leveraging SPC libraries to calculate control limits and identify out-of-control (OOC) signals.

## Key Out-of-Control Events and Clinical Context

**New Starts (XmR):**
- **Month 5 (Above UCL):** FOURIER trial RWE data publication plus ODB PCSK9 listing expansion for high-risk ASCVD patients triggered rapid uptake acceleration
- **Month 14 (Below LCL):** COVID-19 lipid clinic suspensions and healthcare system prioritisation of statin monotherapy caused significant prescribing decline
- **Month 22 (Above UCL):** Increased acute coronary syndrome secondary prevention referrals and provincial FH listing expansion drove sustained growth

**LDL-C Target Achievement (p-chart):**
- **Month 6 (Below LCL):** COVID laboratory monitoring disruptions and delayed dose intensification impacted intermediate outcomes
- **Month 15 (Above UCL):** Amgen EVOLVE programme launch and targeted cardiologist MSL interventions improved adherence and dosing compliance
- **Month 23 (Below LCL):** Generic statin preferential prescribing and ODB formulary restriction tightening reduced PCSK9 intensity of use

## Business Impact

These SPC findings directly informed three critical business decisions: the evidence-based defence of ODB PCSK9 formulary listings based on real-world persistence and efficacy trends; cardiologist MSL territory strategy refinement to target high-variance prescribing regions; and quantification of the EVOLVE programme's clinical and economic return on investment through improved target achievement rates.

## Skills Demonstrated

Statistical process control, real-world evidence analysis, healthcare data integration, Python programming, clinical outcomes measurement, and cross-functional partnership with Medical Affairs and market access teams.
