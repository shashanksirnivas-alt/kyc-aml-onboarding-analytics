# Power BI build guide

1. Open Power BI Desktop and choose **Get data → Text/CSV**.
2. Import `synthetic_application_stage_events.csv` and name the table `FactApplicationStageEvent`.
3. Set `EventDateTime` to Date/Time and `AttemptNumber` to Whole Number.
4. Create a Date table and relate its date column to the date portion of `EventDateTime` (or add a date-only column in Power Query).
5. Add the measures in `DAX_Measures.dax`.
6. Build the proposed pages:
   - Executive overview
   - Funnel and stage conversion
   - Stage-time and queue analysis
   - Exception and rework analysis
   - Control-quality monitoring
   - Channel-access monitoring
7. Add slicers for date, channel, product, customer type and risk tier.
8. Label all visuals as **Synthetic demonstration data**. Do not interpret the sample as actual bank performance.

## Suggested future model
Fact table grain: one application-stage event.
Suggested dimensions: Date, Channel, Product, Stage, Customer Type, Risk Tier, Exception Category.
For a real bank implementation, use approved, minimised and pseudonymised event data; document event definitions, eligibility, exclusions, refresh cadence and metric ownership.
