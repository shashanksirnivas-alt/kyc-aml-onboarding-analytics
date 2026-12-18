# Power BI Build Guide

This guide describes how to build a demonstration dashboard from the synthetic event dataset. The values in the dataset are illustrative and must not be interpreted as actual bank performance.

## 1. Import the data

1. Open Power BI Desktop.
2. Choose **Get data → Text/CSV**.
3. Import `synthetic_application_stage_events.csv`.
4. Name the table `FactApplicationStageEvent`.
5. In Power Query, set `EventDateTime` to Date/Time and `AttemptNumber` to Whole Number.
6. Confirm that `ApplicationID` is retained as text.

## 2. Recommended model

Use an application-stage-event fact table:

| Table | Grain |
|---|---|
| `FactApplicationStageEvent` | One application at one onboarding stage event |
| `DimDate` | One calendar date |
| `DimChannel` | One delivery channel |
| `DimProduct` | One banking product |
| `DimStage` | One onboarding stage |
| `DimCustomerType` | One customer category |
| `DimRiskTier` | One risk tier |
| `DimExceptionCategory` | One reason category |

A denormalised model is sufficient for this synthetic demonstration. For a production implementation, approve and document a governed star schema before deployment.

Create a Date table and relate its date key to the date portion of `EventDateTime`. Add the measures in `DAX_Measures.dax` to the fact table or a dedicated measures table.

## 3. Add filters

Add report slicers for:

- Date
- Channel
- Product
- Stage
- Customer type
- Risk tier
- Exception category

Before comparing routes or customer groups, document eligibility, observation windows, policy versions and data quality. Route selection may be correlated with product, customer characteristics or risk, so a simple route comparison is descriptive unless it is supported by an approved study design.

## 4. Suggested report pages

### Executive overview

- Eligible applications
- Activated applications
- Activation rate
- Applications with exceptions
- Exception share
- A brief warning that all values are synthetic

### Funnel and stage conversion

- Count of applications completing each stage
- Stage conversion
- Abandonment or pending status only if an authoritative inactivity rule is available

### Stage-time and queue analysis

For synthetic data, calculate elapsed time between sequential stage events. In a real implementation, separate:

- Customer response time
- System processing time
- Internal queue time
- External dependency time

Report median and 90th-percentile elapsed time. Do not rely on an average alone.

### Exception and rework analysis

- Applications with exceptions
- Exception share
- Manual review events
- Exception reason by stage
- Attempt count

Reason codes should distinguish technical defects, unreadable evidence, data mismatch, additional due diligence, internal rework and customer correction.

### Control-quality monitoring

The synthetic dataset does not contain reliable file-completeness or post-opening outcomes. Do not estimate these measures as if the source data supported them. In a real implementation, add governed measures for:

- File completeness in quality sampling
- Alert disposition time
- Override rate
- Post-opening remediation
- Material incidents and near misses

### Channel-access monitoring

- Completion by channel
- Exception and retry patterns by channel
- Assisted-support use
- Privacy-protected segment analysis only where lawful and approved

Do not infer discrimination or digital exclusion from lower completion alone. Investigate device, network, language, accessibility, documentation and policy differences.

## 5. Data-quality checks

Before publishing:

- Confirm that application IDs are unique to a case and are not direct identifiers.
- Check that timestamps are logically ordered.
- Check for duplicate stage events.
- Check for missing events or a changed stage instrumentation rule.
- Preserve open-case age separately from completed-case elapsed time.
- Mark unavailable metrics as unavailable, not zero.
- Show the observation window and data refresh date.

## 6. Governance

Every KPI should have:

- A named owner
- A documented numerator and denominator
- A stable event definition
- An eligible-population rule
- A data-quality check
- A refresh cadence
- A target-setting rationale
- An escalation and review process

Do not attach a strict speed target to individual staff incentives without reviewing the risk of premature closure, missed controls or avoidance of complex cases.

## 7. Publication note

Label every visual as **Synthetic demonstration data**. Do not include the synthetic results in a report as evidence of real customer experience, bank performance or regulatory compliance.
