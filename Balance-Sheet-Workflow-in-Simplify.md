# Overview
* Simplify could generate your balance sheet and all the related accounts for you. 
* The following are the inputs that are needed by Simplify for this.
1. Your previous period's balance sheet
2. Your current period's journal
3. Start date of your accounting period
4. End date of your accounting period

## 1. previous period's balance sheet
1. Simplify need your previous period's balance sheet to be stored in a excel sheet.
2. The first row of the excel sheet has to be headings of the balance sheet
3. The data has to be from the second row on wards
4. The 1st column is the serial number named as "S. No."
5. The 2nd column is the "Account"
6. The 3rd column is the "Liability & Equity"
7. The 4th column is the "Assets"
8. The 5th column is the "Total"
9. The Equity accounts are differentiated from the liability accounts by adding (E) at the end of the account name.
10. Simplify reads all rows in the sheet for financial data and it ignores rows that do not have a serial number. This becomes useful for adding the total row.

![](https://github.com/nachiappannk/Simplify/blob/master/Simplify/Documentation/BalanceSheet.png)

