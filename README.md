# Monthly Receipts RMB Summary Process

## Git Naming

Branch name:

```text
feature/monthly-receipts-rmb-summary
```

Commit name:

```text
Add reusable monthly receipts RMB summary workflow
```

Chinese commit name:

```text
新增月度回款折人民币统计通用流程
```

## Purpose

This workflow is used to process monthly Kongyun and WF receipt files, such as May, June, and later months.

For each month, the process should:

- Read Kongyun balance activity data.
- Read WF / WorldFirst transaction data.
- Apply the user-specified monthly exchange rates, usually from the PBOC / CFETS central parity rate on the selected date.
- Summarize foreign-currency receipts by platform and currency.
- Convert each currency amount to RMB.
- Create a final workbook with summary and detail sheets.

## Expected Inputs

For each processing month, collect:

```text
1. Kongyun balance activity report
2. WF / WorldFirst transaction report
3. Exchange rates for the target date
```

Typical exchange-rate source:

```text
PBOC-authorized CFETS RMB central parity rates
```

Important JPY rule:

```text
If the official rate is quoted as 100 JPY/CNY, divide by 100 before applying it to JPY transaction amounts.
```

Example:

```text
100 JPY = 4.2812 CNY
1 JPY = 0.042812 CNY
```

## Output Workbook Structure

The monthly output workbook should contain:

```text
汇总
统计口径
WF明细
空云明细
```

Recommended file naming:

```text
{month}月回款情况.xlsx
```

Examples:

```text
5月回款情况.xlsx
6月回款情况.xlsx
```

## Summary Sheet Logic

The `汇总` sheet should follow this structure:

```text
空云{month}月份入账情况
WF{month}月份入账情况
汇率表
平台小计
总合计
```

Core formula logic:

```text
Currency amount * exchange rate = RMB amount
Kongyun RMB subtotal + WF RMB subtotal = monthly total RMB receipts
```

## Kongyun Inclusion Logic

Only include Kongyun rows that satisfy all of the following:

```text
Type = TRANSFER
Financial Transaction Type = DC_CREDIT
Description contains Aggregated from ... (归集)
Amount is present
Wallet Currency is present
```

Exclude rows such as:

```text
PAYOUT
FEE
CONVERSION_SELL
CONVERSION_BUY
CARD_PURCHASE
CARD_REFUND
ADJUSTMENT
PAYOUT_REFUND
```

Reason:

```text
These rows are payouts, fees, FX conversions, card activity, adjustments, or payout refunds, not original receipt aggregation.
```

## WF Inclusion Logic

Include WF rows that satisfy:

```text
动账类型 = 归集
交易金额 is present
交易币种 is present
```

Use:

```text
交易金额
交易币种
```

If the export format changes, keep the same business logic and map the new column names back to amount and currency.

## Detail Sheet Requirements

Both detail sheets should include the source transaction rows plus two audit columns:

```text
是否计入回款
排除原因
```

For included rows:

```text
是否计入回款 = 是
排除原因 = blank
```

For excluded rows:

```text
是否计入回款 = 否
排除原因 = concise reason
```

## Verification Checklist

Before pushing or sharing the workbook:

- Confirm all expected sheets exist.
- Confirm Kongyun and WF included row counts.
- Confirm each currency subtotal matches the included detail rows.
- Confirm JPY exchange rate is converted correctly from official `100 JPY/CNY` quotation.
- Confirm total RMB receipts equal Kongyun RMB subtotal plus WF RMB subtotal.
- Scan formulas for common Excel errors:

```text
#REF!
#VALUE!
#DIV/0!
#NAME?
#N/A
```

## Suggested PR Description

```markdown
## Summary

- Added reusable monthly receipts RMB summary workflow.
- Standardized Kongyun and WF inclusion/exclusion logic.
- Added detail-sheet audit columns for receipt inclusion tracing.
- Documented exchange-rate handling, including the JPY 100-unit quotation rule.

## Verification

- Checked workbook structure: 汇总, 统计口径, WF明细, 空云明细.
- Verified platform subtotals and monthly RMB total.
- Scanned formulas for common Excel errors.
```
