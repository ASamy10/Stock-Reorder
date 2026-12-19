# Low-Stock Reorder Automation (UiPath)

A UiPath State Machine robot that reads warehouse inventory from `Stock.xlsx`, filters low-stock products using LINQ, calculates reorder quantities, costs, and manager approval status via a dedicated reusable workflow, writes the output workbook `ReorderList.xlsx`, and verifies the business rule with a data-driven test suite.

## State Machine Architecture

![Low-Stock Reorder State Machine](StockReorder/Evidence%20Screenshots/StateMachine_AhmedSamy.png)

### States & Flow
1. **Init Read and Filter** (`Main.xaml`)
   - Reads `StockReorder/Data/Stock.xlsx` (sheet `Stock`, 15 products).
   - Filters low-stock rows using LINQ (`Qty <= ReorderLevel`), returning 8 low products (including `P-05` at its exact reorder level).
   - Guards against empty results and wraps file/read operations in `TryCatch`. On failure, logs the error and transitions via **Init Failed** (`Not initOK`) straight to **Final State**.
2. **Get Next Product State**
   - Iterates through the filtered `DataTable` one product at a time (`index < rowsCount`).
   - Transitions via **Has Next Product** (`hasItem`) to **ProcessProduct State**, or **No More Products** (`Not hasItem`) to **Final State**.
3. **ProcessProduct State**
   - Invokes `CalculateReorder.xaml` for the current product, updates `Order Qty`, `Cost`, and `Status`, increments `index`, and returns via **Product Processed** (`True`).
4. **Final State**
   - If initialization succeeded (`initOK`), writes `StockReorder/Data/Output/ReorderList.xlsx` (sheet `Low Products`) and logs the LINQ summary line:
     `8 low products · Ordered total 14,575.00 EGP · 5 need approval.`
   - If initialization failed, logs a warning and exits cleanly without crashing.

## Business Rule (`CalculateReorder.xaml`)

- **Low-Stock Condition:** `Qty <= ReorderLevel`
- **Order Quantity:** `Order Qty = (ReorderLevel × 2) − Qty`
- **Order Cost:** `Cost = Order Qty × UnitCost`
- **Approval Rule:**
  - `Cost > 10,000` → `Needs approval`
  - `Cost <= 10,000` → `Ordered`

## Data-Driven Testing (`Test_CalculateReorder.xaml`)

Test data is stored in `StockReorder/Data/ReorderTestData_AhmedSamy.xlsx` (sheet `TestCases`) and executed via `UiPath.Testing.Activities` (`VerifyExpression`):

| TestName | Qty | ReorderLevel | UnitCost | ExpectedOrderQty | ExpectedCost | ExpectedStatus |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `ExactReorderLevel` | 10 | 10 | 100 | 10 | 1000 | `Ordered` |
| `Exact10000` | 0 | 10 | 500 | 20 | 10000 | `Ordered` |
| `Above10000` | 0 | 10 | 500.01 | 20 | 10000.2 | `Needs approval` |
| `NormalOrdered` | 5 | 10 | 100 | 15 | 1500 | `Ordered` |
| `NormalApproval` | 5 | 20 | 500 | 35 | 17500 | `Needs approval` |

All 5 variations pass with **100% activity coverage** on `CalculateReorder.xaml`.

## Project Structure

```text
Stock-Reorder/
├── README.md
├── Weekly-Task-handout-(PDF).pdf
└── StockReorder/
    ├── Main.xaml
    ├── CalculateReorder.xaml
    ├── Test_CalculateReorder.xaml
    ├── project.json
    ├── Data/
    │   ├── Stock.xlsx
    │   ├── ReorderTestData_AhmedSamy.xlsx
    │   └── Output/
    │       └── ReorderList.xlsx
    └── Evidence Screenshots/
        ├── StateMachine_AhmedSamy.png
        ├── OutputPanel_AhmedSamy.png
        ├── TestExplorer_AhmedSamy.png
        └── MissingFileVerificationEvidence_AhmedSamy.png
```

## How to Run

1. Open `StockReorder/project.json` in **UiPath Studio** (2025.10 or later).
2. Run **Main.xaml** to generate `StockReorder/Data/Output/ReorderList.xlsx` and view the summary in the **Output** panel.
3. Open **Test Explorer** and run **Test_CalculateReorder** to execute all 5 data-driven test variations.
