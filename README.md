<a id="top"></a>

<div align="center">

# 📦 Low-Stock Reorder Automation

**UiPath State Machine robot for automated warehouse stock auditing, reorder calculation, and manager approval routing.**

[![UiPath Studio](https://img.shields.io/badge/UiPath_Studio-2025.10+-FA4616?style=for-the-badge&logo=uipath&logoColor=white)](https://cloud.uipath.com)
[![Architecture](https://img.shields.io/badge/Architecture-State_Machine-1F6FEB?style=for-the-badge)](#architecture)
[![Tests](https://img.shields.io/badge/Data--Driven_Tests-5%2F5_Passing-2EA44F?style=for-the-badge)](#testing)
[![Coverage](https://img.shields.io/badge/Activity_Coverage-100%25-2EA44F?style=for-the-badge)](#testing)

<br />

[Architecture](#architecture) •
[Business Rule](#business-rule) •
[Data-Driven Tests](#testing) •
[Evidence Gallery](#evidence) •
[Project Structure](#structure) •
[How to Run](#how-to-run)

</div>

---

## ✨ Overview

Every morning, Delta Trading's warehouse checks `Stock.xlsx` (15 products) to find items at or below their reorder level, calculate how many units to order, and route orders exceeding **10,000 EGP** for manager approval.

| Metric | Expected & Observed Result |
| :--- | :--- |
| **Total Products Read** | `15` |
| **Low-Stock Products (`Qty <= ReorderLevel`)** | `8` *(includes `P-05` at exact reorder level)* |
| **Auto-Ordered (`Cost <= 10,000`)** | `3` products — **14,575.00 EGP** |
| **Needs Manager Approval (`Cost > 10,000`)** | `5` products |
| **Missing-File Resilience** | Reaches `Final State` cleanly with 1 error log |

---

<a id="architecture"></a>

## 🧭 State Machine Architecture

<div align="center">

![Low-Stock Reorder State Machine](StockReorder/Evidence%20Screenshots/StateMachine_AhmedSamy.png)

</div>

<details>
<summary><b>🔀 Click to expand Interactive Flow Diagram & State Details</b></summary>

<br />

```mermaid
stateDiagram-v2
    [*] --> InitReadAndFilter : Start
    InitReadAndFilter --> GetNextProduct : Init Succeeded (initOK)
    InitReadAndFilter --> FinalState : Init Failed (Not initOK)
    GetNextProduct --> ProcessProduct : Has Next Product (hasItem)
    ProcessProduct --> GetNextProduct : Product Processed (True)
    GetNextProduct --> FinalState : No More Products (Not hasItem)
    FinalState --> [*]
```

| State | Responsibility |
| :--- | :--- |
| **`Init Read and Filter`** | Reads `Stock.xlsx` (`Stock` sheet), filters low-stock rows with LINQ (`Qty <= ReorderLevel`), guards against empty results, adds `Order Qty`, `Cost`, and `Status` columns, and catches file/read errors (`initOK = False`). |
| **`Get Next Product State`** | Checks `index < rowsCount` and sets `hasItem` to route either to the next product or to `Final State`. |
| **`ProcessProduct State`** | Invokes `CalculateReorder.xaml` for the current row, writes `Order Qty`, `Cost`, and `Status`, and increments `index`. |
| **`Final State`** | When `initOK = True`, writes `Data/Output/ReorderList.xlsx` (`Low Products`) and logs `8 low products · Ordered total 14,575.00 EGP · 5 need approval.` When `initOK = False`, logs a warning and exits cleanly. |

</details>

<div align="right"><a href="#top">↑ Back to top</a></div>

---

<a id="business-rule"></a>

## 📐 Business Rule (`CalculateReorder.xaml`)

Extracted into its own reusable workflow with `In`/`Out` arguments (`in_Qty`, `in_ReorderLevel`, `in_UnitCost` → `out_OrderQty`, `out_Cost`, `out_Status`):

```text
Low Stock    := Qty <= ReorderLevel
Order Qty    := (ReorderLevel × 2) − Qty
Cost         := Order Qty × UnitCost
Status       := "Needs approval"  if Cost > 10,000
                "Ordered"         if Cost <= 10,000
```

<div align="right"><a href="#top">↑ Back to top</a></div>

---

<a id="testing"></a>

## 🧪 Data-Driven Testing (`Test_CalculateReorder.xaml`)

Backed by `StockReorder/Data/ReorderTestData_AhmedSamy.xlsx` (`TestCases` sheet) using `UiPath.Testing.Activities` (`VerifyExpression`) in **Given / When / Then** format.

| TestName | Qty | ReorderLevel | UnitCost | ExpectedOrderQty | ExpectedCost | ExpectedStatus | Result |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| `ExactReorderLevel` | 10 | 10 | 100 | 10 | 1000 | `Ordered` | ✅ Pass |
| `Exact10000` | 0 | 10 | 500 | 20 | 10000 | `Ordered` | ✅ Pass |
| `Above10000` | 0 | 10 | 500.01 | 20 | 10000.2 | `Needs approval` | ✅ Pass |
| `NormalOrdered` | 5 | 10 | 100 | 15 | 1500 | `Ordered` | ✅ Pass |
| `NormalApproval` | 5 | 20 | 500 | 35 | 17500 | `Needs approval` | ✅ Pass |

<div align="right"><a href="#top">↑ Back to top</a></div>

---

<a id="evidence"></a>

## 📸 Evidence Gallery

<details>
<summary><b>🖥️ Output Panel — Full Run Summary</b></summary>
<br />

![Output Panel](StockReorder/Evidence%20Screenshots/OutputPanel_AhmedSamy.png)

</details>

<details>
<summary><b>🧪 Test Explorer — 5/5 Variations Passing (100% Coverage)</b></summary>
<br />

![Test Explorer](StockReorder/Evidence%20Screenshots/TestExplorer_AhmedSamy.png)

</details>

<details>
<summary><b>🛡️ Missing File Resilience — Clean Exit in Final State</b></summary>
<br />

![Missing File Evidence](StockReorder/Evidence%20Screenshots/MissingFileVerificationEvidence_AhmedSamy.png)

</details>

<div align="right"><a href="#top">↑ Back to top</a></div>

---

<a id="structure"></a>

## 🗂️ Project Structure

<details>
<summary><b>📁 Click to expand repository tree</b></summary>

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

</details>

<div align="right"><a href="#top">↑ Back to top</a></div>

---

<a id="how-to-run"></a>

## 🚀 How to Run

1. Open `StockReorder/project.json` in **UiPath Studio** (`2025.10` or later).
2. Run **`Main.xaml`** to generate `StockReorder/Data/Output/ReorderList.xlsx` and inspect the summary line in the **Output** panel.
3. Open **Test Explorer** and run **`Test_CalculateReorder`** to execute all 5 data-driven test cases.

<div align="right"><a href="#top">↑ Back to top</a></div>
