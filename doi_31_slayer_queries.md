# DOI questions: reference Slayer queries (Premier)

## 1. Which branch generated the most new deposits in the last 30 days?

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "branch.branch_name",
      "branch.branch_key",
      "fact_transaction.credit_amount"
    ],
    "filters": [
      "UPPER(account.account_type_description) IN ('CHECKING', 'SAVING', 'CERTIFICATE OF DEPOSIT')",
      "fact_transaction.transaction_post_date >= '2026-11-15'",
      "fact_transaction.transaction_post_date <= '2026-12-14'"
    ],
    "sorts": [
      "fact_transaction.credit_amount desc"
    ],
    "limit": 1
  }
}
```

## 2. What is the product penetration by customer type?

Penetration is the share of a customer type's customers who hold each product: customers holding the product ÷ customers of that type with an open, active account.

```json
{
  "cube": "customer",
  "query": {
    "fields": [
      "customer.customer_type",
      "account.product_minor_description",
      "customer.customer_count"
    ],
    "sorts": ["customer.customer_count desc"],
    "limit": 500
  }
}
```

r2, all customer type count (two row):

```json
{
  "cube": "customer",
  "query": {
    "fields": ["customer.customer_type", "customer.customer_count"],
    "sorts": ["customer.customer_type"]
  }
}
```

## 3. Which 5 branches opened the most consumer accounts this quarter?

Consumer accounts are accounts whose customer type is CONSUMER. This quarter is 1 October to 14 December 2026. Accounts are counted at the account's branch; top 5.

```json
{
  "cube": "account",
  "query": {
    "fields": [
      "branch.branch_name",
      "branch.branch_key",
      "account.account_count"
    ],
    "filters": [
      "customer.customer_type ILIKE 'CONSUMER'",
      "account.open_date >= '2026-10-01'",
      "account.open_date <= '2026-12-14'"
    ],
    "sorts": [
      "account.account_count desc"
    ],
    "limit": 5
  }
}
```

## 4. Which are the top 10 customers by highest loan balance?

Loan balance is the current balance of open, active Loan accounts in the latest snapshot, summed per customer; top 10.

```json
{
  "cube": "fact_daily_account_activity_latest",
  "query": {
    "fields": [
      "customer.customer_name",
      "customer.customer_key",
      "fact_daily_account_activity_latest.total_current_balance"
    ],
    "filters": [
      "account.account_type_description ILIKE 'Loan'"
    ],
    "sorts": [
      "fact_daily_account_activity_latest.total_current_balance desc"
    ],
    "limit": 10
  }
}
```

## 5. Show the deposit volume trend for the last 6 months.

Deposit volume is the number of posted deposits (credit transactions) into Checking, Saving and Certificate Of Deposit accounts, by posting month, from 1 July to 14 December 2026.

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_post_month",
      "fact_transaction.credit_transaction_count"
    ],
    "filters": [
      "UPPER(account.account_type_description) IN ('CHECKING', 'SAVING', 'CERTIFICATE OF DEPOSIT')",
      "fact_transaction.transaction_post_date >= '2026-07-01'",
      "fact_transaction.transaction_post_date <= '2026-12-14'"
    ],
    "sorts": [
      "fact_transaction.transaction_post_month"
    ],
    "limit": 500
  }
}
```

## 6. Which are the top 3 branches by deposit volume over the last 6 months?

The same deposit-volume measure (number of posted deposits into deposit accounts) per account branch, 1 July to 14 December 2026; top 3.

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "branch.branch_name",
      "branch.branch_key",
      "fact_transaction.credit_transaction_count"
    ],
    "filters": [
      "UPPER(account.account_type_description) IN ('CHECKING', 'SAVING', 'CERTIFICATE OF DEPOSIT')",
      "fact_transaction.transaction_post_date >= '2026-07-01'",
      "fact_transaction.transaction_post_date <= '2026-12-14'"
    ],
    "sorts": [
      "fact_transaction.credit_transaction_count desc"
    ],
    "limit": 3
  }
}
```

## 7. Show customers with a mortgage but no linked checking or savings account at the same institution.

Customers with at least one mortgage account (product description contains "mortgage") and no Checking or Saving account.

```json
{
  "cube": "customer",
  "query": {
    "fields": [
      "customer.customer_name",
      "customer.customer_key"
    ],
    "filters": [
      "COUNT_TRUE(account.product_minor_description ILIKE '%mortgage%') >= 1",
      "NOT EXISTS account WHERE UPPER(account_type_description) IN ('CHECKING', 'SAVING')"
    ],
    "limit": 500
  }
}
```

## 8. Show loan performance (delinquent balance) by state.

Outstanding balance (current balance) and delinquent balance (past-due amount) of open, active Loan accounts in the latest snapshot. "By state" is the customer's address state.

```json
{
  "cube": "fact_daily_account_activity_latest",
  "query": {
    "fields": [
      "customer.address_state",
      "fact_daily_account_activity_latest.total_current_balance"
    ],
    "filters": [
      "account.account_type_description ILIKE 'Loan'"
    ],
    "sorts": [
      "fact_daily_account_activity_latest.total_current_balance desc"
    ],
    "limit": 500
  }
}
```

## 9. Show transactions by branch.

The question gives no period, so the agent uses the last 7 days (8 to 14 December 2026): the number of posted transactions per account branch.

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "branch.branch_name",
      "branch.branch_key",
      "fact_transaction.transaction_count"
    ],
    "filters": [
      "fact_transaction.transaction_post_date >= '2026-12-08'",
      "fact_transaction.transaction_post_date <= '2026-12-14'"
    ],
    "sorts": [
      "fact_transaction.transaction_count desc"
    ],
    "limit": 500
  }
}
```

## 10. What branches have the most customers?

Distinct customers with an open, active account, counted at the account's branch.

```json
{
  "cube": "customer",
  "query": {
    "fields": [
      "branch.branch_name",
      "branch.branch_key",
      "customer.customer_count"
    ],
    "sorts": [
      "customer.customer_count desc"
    ],
    "limit": 500
  }
}
```

## 11. Are there unusual increases in transaction count, dollar amount or exception count on the latest date with data, compared with the prior 30 days?

Exceptions are Reversed transactions (Premier). The latest date comes from the freshness measure; the prior 30 days are `<PRIOR_START>` to `<PRIOR_END>`.

r1, latest date with data:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_data_freshness_timestamp"
    ],
    "limit": 1
  },
  "transaction_status": "any",
  "account_status": "any"
}
```

r2, transaction count and amount on the latest date:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_count",
      "fact_transaction.total_transaction_amount"
    ],
    "filters": [
      "fact_transaction.transaction_post_date >= '<LATEST_DATE>'",
      "fact_transaction.transaction_post_date <= '<LATEST_DATE>'"
    ],
    "limit": 1
  }
}
```

r3, transaction count and amount over the prior 30 days:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_count",
      "fact_transaction.total_transaction_amount"
    ],
    "filters": [
      "fact_transaction.transaction_post_date >= '<PRIOR_START>'",
      "fact_transaction.transaction_post_date <= '<PRIOR_END>'"
    ],
    "limit": 1
  }
}
```

r4, exceptions on the latest date:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.exception_transaction_count"
    ],
    "filters": [
      "fact_transaction.transaction_post_date >= '<LATEST_DATE>'",
      "fact_transaction.transaction_post_date <= '<LATEST_DATE>'"
    ],
    "limit": 1
  }
}
```

r5, exceptions over the prior 30 days:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.exception_transaction_count"
    ],
    "filters": [
      "fact_transaction.transaction_post_date >= '<PRIOR_START>'",
      "fact_transaction.transaction_post_date <= '<PRIOR_END>'"
    ],
    "limit": 1
  }
}
```

Then `calculate`: r3 and r5 ÷ 30 give the prior daily averages, compared with r2 and r4 for the latest date.

## 12. Give me a daily operations summary for the latest date with data: transaction count, dollar amount, pending transactions and exceptions.

Premier has no Pending status (see the notes at the top), so there is no pending query. r2 is the agent's step from the cert runs (5 of 10 runs); the local run stopped after r1 because dev has no data for that query.

r1, latest date with data, with its transaction count and amount:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_post_date",
      "fact_transaction.transaction_count",
      "fact_transaction.total_transaction_amount"
    ],
    "sorts": [
      "fact_transaction.transaction_post_date desc"
    ],
    "limit": 1
  }
}
```

r2, exceptions on that date:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.exception_transaction_count"
    ],
    "filters": [
      "fact_transaction.transaction_post_date = '<LATEST_DATE>'"
    ],
    "limit": 1
  }
}
```

## 13. How many deposit accounts (DDA, SAV, COD) were opened on the latest date with data, by account type?

Deposit accounts are Checking, Saving and Certificate Of Deposit. The latest date with data is the latest account open date on or before today.

r1, latest open date:

```json
{
  "cube": "account",
  "query": {
    "fields": [
      "account.open_date"
    ],
    "filters": [
      "UPPER(account.account_type_description) IN ('CHECKING', 'SAVING', 'CERTIFICATE OF DEPOSIT')",
      "account.open_date <= '2026-12-14'"
    ],
    "sorts": [
      "account.open_date desc"
    ],
    "limit": 1
  }
}
```

r2, accounts opened on that date, by account type:

```json
{
  "cube": "account",
  "query": {
    "fields": [
      "account.account_type_description",
      "account.account_count"
    ],
    "filters": [
      "UPPER(account.account_type_description) IN ('CHECKING', 'SAVING', 'CERTIFICATE OF DEPOSIT')",
      "account.open_date = '<LATEST_DATE>'"
    ],
    "limit": 500
  }
}
```

## 14. Which accounts opened in the last 30 days have a customer whose KYC status is not Verified, or who has no identification record on file?

Accounts opened 15 November to 14 December 2026 whose customer's KYC status is not Verified (or is blank), or whose customer has no identification record.

```json
{
  "cube": "account",
  "query": {
    "fields": [
      "account.account_key",
      "account.account_number",
      "account.open_date",
      "customer.customer_name",
      "customer.kyc_status"
    ],
    "filters": [
      "account.open_date >= '2026-11-15'",
      "account.open_date <= '2026-12-14'",
      "customer.kyc_status NOT ILIKE 'Verified' OR customer.kyc_status is null OR NOT EXISTS customer_identification_information"
    ],
    "sorts": [
      "account.open_date desc"
    ],
    "limit": 500
  }
}
```

## 15. As of the latest snapshot, how many open accounts have a negative current balance, and what is the total of those negative balances?

Open means no closed date, so inactive accounts are included (`account_status` is `any` and the query adds `account.closed_date is null`). Count and total of negative current balances in the latest snapshot.

```json
{
  "cube": "fact_daily_account_activity_latest",
  "query": {
    "fields": [
      "account.account_count",
      "fact_daily_account_activity_latest.total_current_balance"
    ],
    "filters": [
      "fact_daily_account_activity_latest.current_balance < 0",
      "account.closed_date is null"
    ],
    "limit": 1
  },
  "account_status": "any"
}
```

## 16. Which accounts incurred overdraft charges on more than one day in the last 30, 60 and 90 days, with the count of days for each window?

Still on hold with the data team: `OVERDRAFT_CHARGES` may not be a per-day charge. The agent uses the cube's fixed 30/60/90-day metrics, which count Checking, DDA and Saving accounts only, end on today's date, and apply "more than one day" to each window (AND).

```json
{
  "cube": "fact_daily_account_activity",
  "query": {
    "fields": [
      "account.account_key",
      "account.account_number",
      "fact_daily_account_activity.overdraft_charge_days_30d",
      "fact_daily_account_activity.overdraft_charge_days_60d",
      "fact_daily_account_activity.overdraft_charge_days_90d"
    ],
    "filters": [
      "fact_daily_account_activity.overdraft_charge_days_30d > 1",
      "fact_daily_account_activity.overdraft_charge_days_60d > 1",
      "fact_daily_account_activity.overdraft_charge_days_90d > 1"
    ],
    "sorts": [
      "fact_daily_account_activity.overdraft_charge_days_90d desc"
    ],
    "limit": 500
  }
}
```

## 17. As of the latest snapshot, how many open accounts have had no transaction in the last 90 days (LAST_TRANSACTION_DATE)?

Open accounts (no closed date, inactive included) whose last transaction date in the latest snapshot is before 16 September 2026 or blank.

```json
{
  "cube": "account",
  "query": {
    "fields": [
      "account.account_count"
    ],
    "filters": [
      "account.closed_date is null",
      "fact_daily_account_activity_latest.last_transaction_date < '2026-09-16' OR fact_daily_account_activity_latest.last_transaction_date is null"
    ],
    "limit": 1
  },
  "account_status": "any"
}
```

## 18. How many deposit accounts (DDA, SAV, COD) were closed in the current month, by account type?

Deposit accounts (Checking, Saving, Certificate Of Deposit) closed 1 to 14 December 2026, by account type. `account_status` is `any` so closed accounts are included.

```json
{
  "cube": "account",
  "query": {
    "fields": [
      "account.account_type_description",
      "account.closed_account_count"
    ],
    "filters": [
      "UPPER(account.account_type_description) IN ('CHECKING', 'SAVING', 'CERTIFICATE OF DEPOSIT')",
      "account.closed_date >= '2026-12-01'",
      "account.closed_date <= '2026-12-14'"
    ],
    "sorts": [
      "account.closed_account_count desc"
    ],
    "limit": 500
  },
  "account_status": "any"
}
```

## 19. What were the ACH transaction count and total amount on the latest date with data, compared with the daily average of the prior 30 days?

ACH is a channel type starting with "ACH". r2 is the agent's step from the cert runs (6 of 10 runs); the local run stopped after r1 because dev has no data for that query.

r1, latest ACH date, with its count and amount:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_post_date",
      "fact_transaction.transaction_count",
      "fact_transaction.total_transaction_amount"
    ],
    "filters": [
      "fact_transaction.channel_type ILIKE 'ACH%'"
    ],
    "sorts": [
      "fact_transaction.transaction_post_date desc"
    ],
    "limit": 1
  }
}
```

r2, ACH count and amount over the prior 30 days:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_count",
      "fact_transaction.total_transaction_amount"
    ],
    "filters": [
      "fact_transaction.channel_type ILIKE 'ACH%'",
      "fact_transaction.transaction_post_date >= '<PRIOR_START>'",
      "fact_transaction.transaction_post_date <= '<PRIOR_END>'"
    ],
    "limit": 1
  }
}
```

Then `calculate`: r2 count ÷ 30 and r2 amount ÷ 30 give the prior daily averages, compared with r1.

## 20. Which ACH transactions have a Returned or Rejected status in the last 30 days?

ACH is a channel type starting with "ACH". Returned and Rejected map to Reversed on Premier. Last 30 days: 15 November to 14 December 2026.

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_key",
      "fact_transaction.transaction_post_date",
      "fact_transaction.channel_type",
      "fact_transaction.transaction_status"
    ],
    "filters": [
      "fact_transaction.channel_type ILIKE 'ACH%'",
      "fact_transaction.transaction_status ILIKE 'Reversed'",
      "fact_transaction.transaction_post_date >= '2026-11-15'",
      "fact_transaction.transaction_post_date <= '2026-12-14'"
    ],
    "sorts": [
      "fact_transaction.transaction_post_date desc"
    ],
    "limit": 500
  }
}
```

## 21. How many check transactions have a Returned or Rejected status on the latest date with data?

r1, latest date with data (no account filter, as the freshness measure requires):

```json
{
  "cube": "fact_transaction",
  "account_status": "any",
  "query": {
    "fields": ["fact_transaction.transaction_data_freshness_timestamp"]
  }
}
```

r2, reversed check transactions on the latest date:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": ["fact_transaction.transaction_count"],
    "filters": [
      "fact_transaction.transaction_description ILIKE ANY ('check %', '% check', '% check %', '%cheque%', 'chk%', '% chk%')",
      "fact_transaction.transaction_status ILIKE 'Reversed'",
      "fact_transaction.transaction_post_date = '<LATEST_DATE>'"
    ]
  }
}
```

## 22. In the latest snapshot, what is the total hold amount, and how many accounts have a hold with reason 'Check Deposit Hold'?

**Not in the data.** The cube has no hold amount or hold reason, so there is no query for this question.

## 23. Which channel types have the highest exception rate (Rejected or Returned) over the last 30 days, with the transaction count for each?

Exception rate is Reversed transactions as a share of all transactions, per channel type, 15 November to 14 December 2026. `transaction_status` is `any` so the exception statuses are counted.

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.channel_type",
      "fact_transaction.exception_rate",
      "fact_transaction.transaction_count"
    ],
    "filters": [
      "fact_transaction.transaction_post_date >= '2026-11-15'",
      "fact_transaction.transaction_post_date <= '2026-12-14'"
    ],
    "sorts": [
      "fact_transaction.exception_rate desc"
    ],
    "limit": 500
  },
  "transaction_status": "any"
}
```

## 24. For loan accounts, how many transactions were Reversed or Returned in the last 30 days, and how many loan accounts have a past-due balance in the latest snapshot?

Reversed covers Returned on Premier. Loan accounts are account type Loan.

r1, Reversed transactions on loan accounts, 15 November to 14 December 2026:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_count"
    ],
    "filters": [
      "account.account_type_description ILIKE 'Loan'",
      "fact_transaction.transaction_status ILIKE 'Reversed'",
      "fact_transaction.transaction_post_date >= '2026-11-15'",
      "fact_transaction.transaction_post_date <= '2026-12-14'"
    ],
    "limit": 1
  }
}
```

r2, loan accounts with a past-due balance in the latest snapshot:

```json
{
  "cube": "fact_daily_account_activity_latest",
  "query": {
    "fields": [
      "fact_daily_account_activity_latest.past_due_account_count"
    ],
    "filters": [
      "account.account_type_description ILIKE 'Loan'"
    ],
    "limit": 1
  }
}
```

## 25. How many customers have KYC status Pending, Expired or Failed, and which customers are they?

Customers with an open, active account and KYC status Pending, Expired or Failed.

r1, how many:

```json
{
  "cube": "customer",
  "query": {
    "fields": [
      "customer.customer_count"
    ],
    "filters": [
      "UPPER(customer.kyc_status) IN ('PENDING', 'EXPIRED', 'FAILED')"
    ],
    "limit": 1
  }
}
```

r2, which customers:

```json
{
  "cube": "customer",
  "query": {
    "fields": [
      "customer.customer_key",
      "customer.customer_name",
      "customer.kyc_status"
    ],
    "filters": [
      "UPPER(customer.kyc_status) IN ('PENDING', 'EXPIRED', 'FAILED')"
    ],
    "limit": 500
  }
}
```

## 26. Which customers have an identification record that is expired or has no verification date, or have no address or tax ID on file?

An identification record that expired before 14 December 2026 or has no verification date, or no street address, or no tax ID (tax ID type Not Present).

```json
{
  "cube": "customer",
  "query": {
    "fields": [
      "customer.customer_key",
      "customer.customer_name",
      "customer.address_line_1",
      "customer.tax_id_description_1"
    ],
    "filters": [
      "customer_identification_information.identification_expiration_date < '2026-12-14' OR customer_identification_information.identification_verification_date is null OR customer.address_line_1 is null OR customer.address_line_1 = '' OR customer.tax_id_description_1 ILIKE 'Not Present'"
    ],
    "limit": 500
  }
}
```

## 27. Which FEE transactions have a Waived or Reverse status in the last 30 days, with count and amount?

Fee transactions are found by the fee name in the description. Premier has no Waived status and Reverse means Reversed. Last 30 days: 15 November to 14 December 2026.

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_description",
      "fact_transaction.transaction_count",
      "fact_transaction.total_transaction_amount"
    ],
    "filters": [
      "fact_transaction.transaction_description ILIKE ANY ('%fee%', '%charge%', '%overdraft%', 'nsf%', '% nsf%', '%sufficient fund%')",
      "fact_transaction.transaction_status ILIKE 'Reversed'",
      "fact_transaction.transaction_post_date >= '2026-11-15'",
      "fact_transaction.transaction_post_date <= '2026-12-14'"
    ],
    "sorts": [
      "fact_transaction.total_transaction_amount desc"
    ],
    "limit": 500
  }
}
```

## 28. Which transactions over $10,000 in the last 7 days were more than 3 times that customer's average transaction amount?

The customer's average is over all of the customer's posted transaction history (the first clarification option). Last 7 days: 8 to 14 December 2026.

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_key",
      "customer.customer_name",
      "fact_transaction.transaction_post_date",
      "fact_transaction.transaction_base_amount",
      "fact_transaction.customer_historical_avg_transaction_amount",
      "fact_transaction.transaction_to_customer_historical_avg_ratio"
    ],
    "filters": [
      "fact_transaction.transaction_base_amount > 10000",
      "fact_transaction.transaction_post_date >= '2026-12-08'",
      "fact_transaction.transaction_post_date <= '2026-12-14'",
      "fact_transaction.transaction_to_customer_historical_avg_ratio > 3"
    ],
    "sorts": [
      "fact_transaction.transaction_post_date desc"
    ],
    "limit": 500
  }
}
```

## 29. In the latest snapshot, what share of total deposit balance is held by the top 10 customers, by account type and by branch state, and how many accounts hold more than $250,000?

Previously on hold for management clarification; this is the agent's reading with the first option for every question: the share of the bank's total deposit balance (Checking, Saving, Certificate Of Deposit) in the latest snapshot. Branch state is named in the question, so it is `branch.branch_state`.

r1, total deposit balance:

```json
{
  "cube": "fact_daily_account_activity_latest",
  "query": {
    "fields": [
      "fact_daily_account_activity_latest.total_current_balance"
    ],
    "filters": [
      "UPPER(account.account_type_description) IN ('CHECKING', 'SAVING', 'CERTIFICATE OF DEPOSIT')"
    ],
    "limit": 1
  }
}
```

r2, top 10 customers by deposit balance:

```json
{
  "cube": "fact_daily_account_activity_latest",
  "query": {
    "fields": [
      "customer.customer_name",
      "customer.customer_key",
      "fact_daily_account_activity_latest.total_current_balance"
    ],
    "filters": [
      "UPPER(account.account_type_description) IN ('CHECKING', 'SAVING', 'CERTIFICATE OF DEPOSIT')"
    ],
    "sorts": [
      "fact_daily_account_activity_latest.total_current_balance desc"
    ],
    "limit": 10
  }
}
```

r3, accounts holding more than $250,000, by account type and branch state:

```json
{
  "cube": "fact_daily_account_activity_latest",
  "query": {
    "fields": [
      "account.account_type_description",
      "branch.branch_state",
      "account.account_count"
    ],
    "filters": [
      "UPPER(account.account_type_description) IN ('CHECKING', 'SAVING', 'CERTIFICATE OF DEPOSIT')",
      "fact_daily_account_activity_latest.current_balance > 250000"
    ],
    "limit": 500
  }
}
```

r4, the top 10 customers' balance by account type and branch state (`<TOP_10_CUSTOMER_KEYS>` = the 10 keys from r2):

```json
{
  "cube": "fact_daily_account_activity_latest",
  "query": {
    "fields": [
      "account.account_type_description",
      "branch.branch_state",
      "fact_daily_account_activity_latest.total_current_balance"
    ],
    "filters": [
      "UPPER(account.account_type_description) IN ('CHECKING', 'SAVING', 'CERTIFICATE OF DEPOSIT')",
      "customer.customer_key IN ('<TOP_10_CUSTOMER_KEYS>')"
    ],
    "limit": 500
  }
}
```

Then `calculate`: the sum of r2 ÷ r1 is the top 10 customers' overall share; r4 ÷ r1 is the share by account type and branch state; the sum of r3 is the number of accounts over $250,000.

## 30. For transactions in the last 30 days, how do daily counts and amounts differ when grouped by transaction date versus posting date?

Two daily series over the same 30 days, shown side by side.

r1, by transaction (initiation) date:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_date",
      "fact_transaction.transaction_count",
      "fact_transaction.total_transaction_amount"
    ],
    "filters": [
      "fact_transaction.transaction_status ILIKE 'Completed'",
      "fact_transaction.transaction_date >= '2026-11-05'",
      "fact_transaction.transaction_date <= '2026-12-04'"
    ],
    "sorts": ["fact_transaction.transaction_date"],
    "limit": 500
  }
}
```

r2, by posting date:

```json
{
  "cube": "fact_transaction",
  "query": {
    "fields": [
      "fact_transaction.transaction_post_date",
      "fact_transaction.transaction_count",
      "fact_transaction.total_transaction_amount"
    ],
    "filters": [
      "fact_transaction.transaction_status ILIKE 'Completed'",
      "fact_transaction.transaction_post_date >= '2026-11-05'",
      "fact_transaction.transaction_post_date <= '2026-12-04'"
    ],
    "sorts": ["fact_transaction.transaction_post_date"],
    "limit": 500
  }
}
```

## 31. Which collateral records have a last appraisal older than 12 months, are in a flood zone, or have no lien position recorded?

One row per collateral record. "Older than 12 months" means appraised before 4 December 2025.

```json
{
  "cube": "collateral",
  "query": {
    "fields": [
      "account.account_number",
      "collateral.collateral_key",
      "collateral.collateral_type_description",
      "collateral.last_appraised_date"
    ],
    "filters": [
      "collateral.last_appraised_date < '2025-12-04' OR collateral.is_property_flood_zone_flag ILIKE 'Y' OR collateral.lien_position is null"
    ],
    "sorts": ["collateral.last_appraised_date"],
    "limit": 500
  }
}
```