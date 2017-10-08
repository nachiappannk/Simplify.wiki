# 1. Overview
* Simplify could generate your balance sheet and all the related accounts for you.
* The following are the steps that are needed to be done in Simplify for this.
1. Launch the application by double clicking SimplifyUi.exe
2. Make sure "Books Of Account" is chosen in the workflow selection
3. Choose the excel file that contains the current periods journal
4. Choose the sheet that contains the journal. (Once the excel file is chosen, then all the sheets in it are listed)
5. Choose the excel file that contains the previous period's balance sheet
6. Choose the sheet that contains the balance sheet
7. Select starting date of the accounting period
8. Select ending date of the accounting period
9. Click on Generate button. The button is enabled when all the above steps are done.
### Image 1: Books of Account Generation
![](https://github.com/nachiappannk/Simplify/blob/master/Simplify/Documentation/BooksOfAccount.PNG)
10. Once the output file is generated. The errors that in the process are displayed.
### Image 2: Error message
![](https://github.com/nachiappannk/Simplify/blob/master/Simplify/Documentation/BooksOfAccountErrorMessages.png)

## 1.1. Balance Sheet Format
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

### Image 3: Balance Sheet Format
![](https://github.com/nachiappannk/Simplify/blob/master/Simplify/Documentation/BalanceSheet.png)

