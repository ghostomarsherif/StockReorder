# StockReorder — Omar Sherif

Delta Trading | Sprint 3, Week 5

## Open and run

1. Extract the submission ZIP and open `StockReorder/project.json` in UiPath Studio 2025.10 or later.
2. Allow Studio to restore the System, Excel and Testing activity packages before running.
3. Run `Main.xaml` with `Data/Stock.xlsx` in place. The robot saves `Data/Output/ReorderList.xlsx`, sorted by descending cost, using the report template in Data.
4. The last custom Info log should read:
   `8 low products · Ordered total 14,575.00 EGP · 5 need approval`.

## State Machine

- Start and find low stock: read the Stock worksheet, validate columns and use LINQ to find low-stock rows (Qty <= ReorderLevel); initialize the typed output table.
- Pick next product: select one row by index, or Nothing when no rows remain.
- Handle product: invoke `CalculateReorder.xaml`, append the result, log the decision, and increment the index.
- Finish run: write and summarize a successful report; otherwise log the reason and end without making a new report.

The separate rule returns quantity, cost and status. Only costs strictly greater than 10,000 EGP require approval.

## Test Explorer

Open View > Panels > Test Explorer and run all cases.
- `TestCalculateReorder.xaml` uses six native data variations. The data comes from sheet Cases in `Data/TestData/ReorderTestData_OmarSherif.xlsx` and the matching variation JSON is included under `.variations`.
- `TestReorderWorkbook.xaml` reads that same Excel workbook and verifies quantity, cost and status for each row.

If the imported variations do not appear, right-click TestCalculateReorder in Test Explorer, choose Add Test Data, select File, browse to the Excel workbook above, choose the Cases worksheet and import all six rows and columns. Keep the argument names matching the worksheet headers. Run the variations in Test Explorer (not Run File).

To prove the threshold test detects a change, temporarily change the threshold in CalculateReorder.xaml from 10000D to 10001D, rerun the tests (JustOver10000 fails), restore 10000D and rerun all tests.

## Missing file check

1. Rename Data/Stock.xlsx temporarily to Data/Stock_renamed.xlsx.
2. Run Main.xaml. It should go directly from Start to Finish and log a single error describing the missing file.
3. Restore the name to Stock.xlsx and run Main.xaml again.

## Submission

After the normal Studio run, copy the output workbook to the submission root as ReorderList_OmarSherif.xlsx. Capture OutputPanel_OmarSherif.png showing the full-run summary and TestExplorer_OmarSherif.png showing all six variations passing. Commit and push the project to a public GitHub repository using Studio's Git integration, then paste its URL in GitHub.txt at the submission root.
