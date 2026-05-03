### AmaliTech_project_submission
## A. The Executive Summary
Veridi's review crisis stems from inaccurate delivery promises, regional carrier failures, and product quality issues. Only fixing all three simultaneously — not just speed — will restore customer trust permanently.
## B. Project Links
Link to Notebook: https://colab.research.google.com/drive/1l8bxUcU7V9tsSoUrGWoIqoKSBV4gtPRa?usp=sharing
Link to Dashboard: https://app.powerbi.com/links/lLpuWIQJMG?ctid=3110c454-6298-4bf6-a99e-5ffc74253e80&pbi_source=linkShare
Link to Presentation: https://canva.link/4au9yexsgcrk5zh
# Technical Explanation
## C.I. Technical Explanation — Data Cleaning

**Duplicate Removal:** A 1-to-many join between Orders 
and Reviews produced 551 duplicate rows (orders with 
multiple reviews). Resolved by keeping the most recent 
review per order_id, restoring the clean 99,441 row count.

**Missing Values:** Treated by business meaning — not 
blanket fills. Undelivered orders (2,971) were excluded 
from delay analysis but retained in a separate 
undelivered_df flagged by delivery_flag column. Missing 
review scores (768) filled with 0 and flagged via 
has_review column. Missing comments filled with 
"No review message". Financial nulls filled with 0. 
Date columns kept as null since Power BI handles these 
correctly and filling would corrupt time analysis.

**Date Conversion:** All 5 date columns converted from 
string to datetime64[ns] using pd.to_datetime() before 
any delay arithmetic was performed.

**Category Translation:** 32,328 of 32,951 Portuguese 
product categories translated to English using the 
provided translation CSV. 623 untranslated categories 
labelled "uncategorized".

**Final Output:** One clean master file — 
veridi_master_dashboard_CLEAN.csv — containing 
99,441 rows × 29 columns, ready for Power BI 
with no further transformation required.

## c.II. Explaining My "Candidate's Choice" addition.
I created two bar charts to identify where customer dissatisfaction is most concentrated.
The first chart highlights the top 10 states with the lowest average review scores, allowing us to pinpoint geographic areas where customers are consistently less satisfied.
The second chart focuses on product categories, showing which types of products tend to receive lower ratings. This helps us understand whether certain items are more difficult to deliver or meet customer expectations.
These visualizations make it easy to compare performance and prioritize areas that require operational improvement.


