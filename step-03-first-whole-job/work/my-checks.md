# My Checks

## Warm-up 1: Exact matches

I independently checked all five payments: PAY-9001, PAY-9002, PAY-9003, PAY-9004 and PAY-9006.

All five matched their invoice customer, reference and remaining open amount.

## Warm-up 2: Problematic payments

I independently checked all five payments:

- PAY-9035: Partial payment. Payment amount was $50.49 and remaining open amount was $100.99.
- PAY-9036: Overpayment. Payment amount was $401.05 and remaining open amount was $281.05.
- PAY-9039: Exact match. Both amounts were $792.45.
- PAY-9040: Invoice was already paid. Remaining open amount was $0.00.
- PAY-9042: Invoice reference INV-9999 was not found in invoices.csv. Payment amount was $212.40.

All five findings agreed with Claude's results.

## Full 42-payment job verification

I independently verified the complete payment-matching job:

- **42 payment rows** verified against the source CSV
- **Total amount $31,367.91** independently recalculated and checked in Google Sheets
- **42 unique payment IDs** — no missing or duplicate IDs confirmed by diff against source
- **34 matched, 8 needs a person** — counts confirmed by counting result column

### Specific payment checks

**PAY-9037 (Riverside Deli, $495.46):** C010 is Riverside Deli in customers.csv. INV-4220 for C010 has remaining open $495.46. The payment reference is "OCT STATEMENT", not INV-4220. Per policy §8, a payment we cannot match exactly to an invoice by reference is never applied by guesswork. Kept as needs a person.

**PAY-9038 (Westgate College Catering, $2,838.61):** INV-4256 ($1,442.92) and INV-4197 ($1,395.69) are both open invoices for C019 (Westgate College Catering). Their combined amount equals the payment. The email from Westgate confirms this split. However, multiple-invoice allocation still needs a person to verify per policy §8. Kept as needs a person.

**PAY-9041 (KESTREL EVENTS LTD, $640.00):** "KESTREL EVENTS LTD" not found in customers.csv. Reference "KESTREL 2211" splits into "KESTREL" and "2211" — neither exists in invoices.csv. Unknown payer with invalid reference. Kept as needs a person.

**PAY-9035 (Bluebell Tea House, $50.49):** Partial payment. Payment was $50.49 and the remaining open amount on INV-4247 was $100.99.

**PAY-9036 (Station Square Kiosks, $401.05):** Overpayment. Payment was $401.05 and the remaining open amount on INV-4242 was $281.05, leaving $120 excess.

**PAY-9039 (Sunny Side Diner, $792.45):** The $792.45 payment references INV-4215, which was already matched by PAY-9001. It needs a person to review the duplicate payment.

**PAY-9040 (Quarry Lane Café, $152.91):** INV-4122 was already marked Paid, with $0 remaining open. The new payment was $152.91.

**PAY-9042 (Little Fern Café, $212.40):** INV-9999 does not exist in invoices.csv. The payment was $212.40.