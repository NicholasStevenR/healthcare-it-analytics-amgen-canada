# Prolia (Denosumab) New Starts and 12-Month Injection Persistence SPC Analytics

## Project Overview

I developed real-world evidence monitoring for Prolia (denosumab) initiation and treatment persistence across Amgen Canada's osteoporosis stakeholder network. Given the critical clinical consequence of missed injections—rapid bone density rebound and fracture risk—this project prioritised 12-month injection persistence as a quality metric alongside new patient uptake across osteoporosis clinics and primary care settings.

## Methods and Data Sources

I designed a dual-metric SPC framework comprising an XmR control chart for monthly new starts (X-bar=284.2 new starts/month) and a p-chart for 12-month injection persistence (p-bar=78.4%, n=500 eligible patients). These charts enabled early detection of system disruptions and intervention effectiveness.

Data sources included IQVIA and Brogan Canadian osteoporosis prescribing databases, provincial fracture liaison service registries, and DXA scan records from affiliated bone health clinics. Python-based SPC analysis calculated control limits (±3 sigma) and flagged statistically significant shifts requiring investigation.

## Key Out-of-Control Events and Clinical Interpretation

**New Starts (XmR):**
- **Month 5 (Above UCL):** ODB bone fragility fracture prevention listing expansion coupled with FRAX risk assessment tool clinical integration accelerated treatment initiation
- **Month 14 (Below LCL):** COVID-19 DXA scan moratorium and bone health clinic temporary closures created a diagnostic and care delivery bottleneck
- **Month 22 (Above UCL):** ODB expanded listing criteria for high-risk patients and provincial 3+ vertebral fracture indication approval drove sustained new patient acquisition

**Injection Persistence (p-chart):**
- **Month 6 (Below LCL):** COVID-related appointment deferrals caused critical missed doses; this OOC signal was clinically urgent given rebound bone loss pathophysiology
- **Month 15 (Above UCL):** Amgen-supported bone health nurse navigator programme and automated injection reminder system significantly improved adherence and appointment compliance
- **Month 23 (Below LCL):** Biosimilar denosumab regulatory pathway uncertainty at patent renewal created formulary hesitation and patient switching behaviour

## Business Impact

These SPC findings supported three key strategic initiatives: evidence-based submissions to ODB for bone health formulary policy expansion; structured partnership agreements with fracture liaison services to embed Prolia in prevention protocols; and quantified clinical outcomes from the nurse navigator programme to support programme expansion funding and model replication across additional care sites.

## Skills Demonstrated

Statistical process control, real-world evidence generation, healthcare data integration, clinical outcome measurement, Python programming, stakeholder engagement with fragmented care delivery systems, and programme evaluation in highly regulated healthcare environments.
