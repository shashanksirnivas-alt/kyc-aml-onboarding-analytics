# KYC & AML Digital Banking Onboarding Analytics

An MBA Business Analytics project examining how KYC and AML controls affect digital banking onboarding efficiency in India. The project combines a secondary-research report with a proposed Power BI measurement model and clearly labelled synthetic demonstration data.

**Project title:** *Beyond Compliance: Decoding the Impact of KYC and AML on Digital Banking Onboarding Efficiency*

**Student:** Shashank S

**Programme:** MBA, Business Analytics, Amity University Online

**Academic year:** 2025

## Project objective

The project analyses the stages of digital onboarding, the plausible effects of KYC and AML controls on customer effort and process performance, and the measures needed to evaluate service, operational, control-quality and inclusion outcomes together.

The analysis distinguishes:

- Regulatory requirements from implementation choices
- Observed public evidence from analytical interpretations
- Necessary due diligence from avoidable rework
- Digital accessibility from universal inclusion
- Synthetic demonstration metrics from bank-level performance

## Repository contents

| File | Purpose |
|---|---|
| `KYC_AML_Project_Report.pdf` | Final 52-page project report |
| `KYC_AML_Project_Report_Source.docx` | Editable source document for the report |
| `KYC_AML_Project_Presentation.pptx` | Presentation summarising the project |
| `synthetic_application_stage_events.csv` | Synthetic application-stage event data |
| `DAX_Measures.dax` | Starter DAX measures for Power BI |
| `POWERBI_BUILD_GUIDE.md` | Power BI data-model and report-build instructions |

## Key findings

- Onboarding efficiency is a balanced outcome covering completion, elapsed time, customer effort, control integrity and access.
- Digital identity and assisted routes serve different customer and operational needs; neither route is inherently superior.
- Risk-based routing may allocate review effort proportionately, but it requires documented criteria, governance and outcome monitoring.
- Repeated capture, unclear instructions, technical failures and fragmented handoffs are plausible sources of avoidable effort.
- Median and 90th-percentile processing time should be viewed with queue age and control-quality measures.
- Public payment and inclusion statistics provide context, but they do not measure a bank's onboarding completion or processing time.

## Onboarding stages

The report models the journey in the following stages:

1. Application initiation and consent
2. Data capture
3. Identity verification
4. Screening and risk assessment
5. CDD completion and clarification
6. Decision and activation
7. Record integrity and monitoring transition

## Synthetic data

`synthetic_application_stage_events.csv` demonstrates one row per application-stage event. It contains:

- Pseudonymous application IDs
- Event timestamps
- Stage and status
- Channel, product and customer type
- Risk tier
- Exception category
- Attempt number

The data is entirely synthetic and must not be presented as real customer behaviour or actual bank performance.

## Balanced KPI framework

The proposed dashboard measures four dimensions:

| Dimension | Example measures |
|---|---|
| Customer journey | Eligible completion, stage conversion, median time, 90th-percentile time, abandonment, complaints |
| Operations | First-time-right, resubmission, queue age, manual-review share, exception resolution |
| Control quality | File completeness, alert disposition, override rate, post-opening remediation, incidents |
| Inclusion and access | Route availability, completion by channel, assisted support, retry and failure patterns |

Detailed KPI definitions, cautions and calculation examples are in Chapter 4 of the report.

## Power BI

This repository does not contain a native `.pbix` file. To build the demonstration:

1. Open Power BI Desktop.
2. Import `synthetic_application_stage_events.csv`.
3. Follow `POWERBI_BUILD_GUIDE.md`.
4. Add the measures from `DAX_Measures.dax`.
5. Label every report page as using **Synthetic demonstration data**.

The guide proposes a fact table at application-stage-event grain, with dimensions for date, channel, product, stage, customer type, risk tier and exception category.

## Evidence and regulatory scope

The report uses public RBI directions and amendments, FATF and NIST guidance, RBI and World Bank financial-inclusion material, selected academic research and official payment-system statistics.

This project is not legal advice, a compliance opinion or a bank audit. Regulatory applicability depends on the institution and customer type, and the operative current instrument and amendments must be checked before implementation.

## Data integrity and ethics

No bank internal records, customer data or employee records were collected for the project. Any future bank-level study should use institutional approval, purpose limitation, data minimisation, role-based access, secure storage, approved retention periods and privacy-protective reporting.

## How to use this repository

- Read `KYC_AML_Project_Report.pdf` for the complete analysis and findings.
- Use `KYC_AML_Project_Presentation.pptx` for an academic presentation.
- Use `POWERBI_BUILD_GUIDE.md` and `DAX_Measures.dax` for the synthetic Power BI demonstration.
- Use `KYC_AML_Project_Report_Source.docx` to edit or extend the report.
