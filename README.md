
Insurance Data Quality Framework POC Dataset

Files Included:
1. DIM_CUSTOMER.csv
2. DIM_POLICY.csv
3. FACT_CLAIMS.csv
4. FACT_PREMIUM.csv
5. DIM_DQ_RULE.csv
6. FACT_DQ_RESULTS.csv
7. AUDIT_LOG.csv

Intentional Data Quality Issues Included:
- Null values
- Duplicate records
- Invalid email formats
- Invalid foreign keys
- Negative premium amounts
- Invalid business rule scenarios
- Timeliness and audit simulation

Recommended Usage:
- Snowflake COPY INTO testing
- DQ framework validation
- Power BI dashboards
- Audit & governance demonstrations
- Masking policy demonstrations
