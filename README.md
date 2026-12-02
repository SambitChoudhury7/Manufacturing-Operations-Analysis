# Manufacturing Plant Operations Analytics Dashboard

## Overview

An end-to-end operational analysis of a manufacturing plant across six months (January to June 2025) using Excel (Power Query, Pivot Tables) and Power BI.

The project analyzes 1,855 production batches alongside downtime, quality, shift roster, and target records to identify where the plant loses output, time, and quality.

The analysis focuses on pinpointing operational bottlenecks, cost efficiency, and planning gaps to guide management priorities.

## Tools

Excel (Power Query for data cleaning, modeling, and transformation; Pivot Tables for exploratory and business analysis) → Power BI (one-page executive dashboard and visualization)

## Data

Six months of manufacturing operations data (Jan–Jun 2025) across five raw tables: `production`, `downtime`, `quality`, `shift_roster`, and `targets`.

The original dataset is a practice dataset containing real-world data quality issues including inconsistent date formats, unstandardized shift labels, text stored in numeric columns, duplicate entries, and missing values.

## Methodology

- Standardized date formats, shift labels, machine IDs, and product IDs across all five raw tables in Power Query
- Converted text-formatted numeric fields, removed duplicates, and audited missing records
- Built the core batch analysis table in Power Query by combining production, quality, machine, product, and shift roster records (1,855 batches)
- Kept the downtime table separate from batch records to prevent double-counting (only ~36% of downtime minutes matched a specific batch)
- Answered core operational questions using Pivot Tables and built a one-page Power BI dashboard

Key definitions and handling rules:

- **Good Units** = Estimated from production volume and sampled defect counts
- **Cost per Good Unit** = Total production cost / estimated good units
- **Unmatched Shift Labels** = Categorized as `Unknown` where timestamps did not align with roster hours
- **Missing Values** = Missing labor costs, defect counts, and `Batch_IDs` were preserved as blanks rather than imputed

## Key Findings

### Production Plan & Target Attainment

- The plant achieved approximately 91% of its batch production plan overall, with all 5 production lines performing within ~1.2 percentage points of each other
- Management's monthly targets were exceeded in 34 of 36 product-months, indicating that monthly targets are set too conservatively compared to actual plant capacity and batch plans

### Downtime & Equipment Bottlenecks

- **Assembly Station 1** accounted for the largest share of lost time at approximately 15% of total plant downtime
- **Breakdowns** were the primary driver of lost time, responsible for 31% of total downtime

### Quality & Defect Rates

- Overall plant defect rate stood at 2.86%
- **Assembly Station 1** recorded the highest machine-level defect rate at 3.22%, making it both the top downtime bottleneck and the primary quality risk
- Shift **S1** showed a higher defect rate relative to other shifts, flagged for closer operational review

### Unit Cost Efficiency

- Estimated cost per good unit averaged approximately ₹62
- Unit cost remained consistent across different product lines

## Recommendations

- **Prioritize Assembly Station 1:** Audit preventive maintenance schedules and quality checks on Assembly Station 1, as it leads both downtime (~15%) and defect rates (3.22%)
- **Target Breakdown Reduction First:** Focus maintenance resources on unplanned breakdowns (31% of downtime) to recover the largest block of lost operating hours
- **Recalibrate Plans and Targets:** Align management's monthly targets (beaten in 34/36 product-months) with batch production plans (~91% attainment) so performance benchmarks reflect realistic capacity
- **Investigate Shift S1 Quality:** Treat Shift S1's elevated defect rate as a diagnostic flag—review staffing, handoffs, or machine settings before drawing causal conclusions

## Dashboard

The one-page Power BI dashboard includes:

- Production Plan Attainment % (Overall & by Line)
- Monthly Target vs. Actual Performance (by Product & Month)
- Total Downtime & Breakdown Share %
- Top Machines by Downtime
- Overall Defect Rate % & Defect Rate by Machine / Product
- Shift Performance Comparison (Output, Downtime, Quality)
- Estimated Cost per Good Unit (₹) by Product

### Dashboard Preview

<img width="1371" height="801" alt="Screenshot 2026-12-01 161013" src="https://github.com/user-attachments/assets/95015e98-49f2-42e1-9f4b-0d8ca7e9c669" />

## Limitations

- Downtime is not joined to batches. It would double-count, and only about 36% of downtime minutes match a batch.
- Odd shift labels are marked Unknown, because they didn't match the roster hours.
- Missing values (labour cost, defect counts, some Batch_IDs) were left blank, not filled.
- Good units are an estimate from sampled defect counts.
- Practice data: patterns show association, not cause.
