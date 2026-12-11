# Interview Preparation

## Technical questions

### 1. What does a `LEFT JOIN` do?

It keeps every row from the left table and adds matching columns from the right table. If there is no match, the right-side columns are `NULL`. I would use it to retain all transactions while checking whether each `agent_id` exists in the agent registry.

### 2. How do you handle missing data?

First I measure how much is missing, where it occurs, and whether the pattern is meaningful. I check the source and likely impact before choosing to correct, exclude, or impute values. For the agent audit, I imputed 20 missing or invalid amounts with the median, kept an imputation flag, and documented the decision so the values remained auditable.

### 3. When would you use the mean versus the median?

The mean uses every value and works well for fairly balanced data without extreme outliers. The median is more resistant to skew and unusually large values, so it can better represent a typical transaction amount in a long-tailed dataset. I compare both with a distribution plot and the business context.

### 4. What does a p-value mean?

It is the probability, assuming the null hypothesis and test assumptions are true, of observing a result at least as extreme as the one measured. It is not the probability that the null hypothesis is true. In my generated A/B sample, conversion was 13.81% in Group B versus 10.46% in Group A (`p = 0.0061`); I also flagged a sample-ratio mismatch for investigation before treating the result as decision-ready.

### 5. How would you investigate a sudden drop in sales?

I would first confirm the metric definition, data freshness, and whether the drop is real or a reporting issue. Then I would compare it with a suitable baseline and segment by date, product, branch, channel, and customer type. I would check stock availability, prices, promotions, refunds, and operational changes, then summarize the strongest evidence and recommend a follow-up test.

## Behavioural questions — STAR stories

### Tell me about a time you improved data quality

- **Situation:** In a generated mobile-money agent dataset, 612 transaction rows included duplicate IDs, missing or invalid amounts, inconsistent date formats, outliers, and unregistered agents.
- **Task:** Prepare data for analysis without hiding unresolved quality issues.
- **Action:** I built a pandas cleaning pipeline, removed duplicate transaction IDs, imputed 20 amounts with an audit flag, standardized dates, flagged 53 outliers, and retained seven unregistered agents under an `Unknown` category.
- **Result:** The output contained 600 unique rows with documented transformations and exception flags for downstream analysis.

### Tell me about a time you used analysis to communicate a finding

- **Situation:** A generated student dataset contained 1,200 learners across six counties and several potential influences on marks.
- **Task:** Identify a useful pattern and communicate it without presenting correlation as causation.
- **Action:** I explored the data and fitted a simple regression in Python, then summarized the findings in a board-style report and dashboard.
- **Result:** Study hours and marks were positively correlated (`r = 0.704`, `R² = 0.495`); the model estimated about 2.12 additional marks per weekly study hour. I described this as an association, not proof that study time alone caused the difference.
