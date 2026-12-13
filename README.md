# SAP S/4HANA Advanced P2P Control Tower: End-to-End Procurement Automation, Exception Handling & Supplier KPI Analytics

![SAP S/4HANA](https://img.shields.io/badge/SAP-S%2F4HANA%20MM-008FD3?style=for-the-badge&logo=sap&logoColor=white)
![Integration](https://img.shields.io/badge/Integration-MM--FI%20%7C%20MRP%20Live-2E7D32?style=for-the-badge)
![Analytics](https://img.shields.io/badge/KPI-OTIF%20%26%20GR%2FIR%20Audit-F57C00?style=for-the-badge)

## 1. Executive Summary & Business Scenario
This portfolio project simulates an end-to-end **Procure-to-Pay (P2P)** operational workflow for a manufacturing plant in **Hamburg, Germany (Plant `1010` / Company Code `1010`)**. Managing three core industrial raw materials (`MRP-MAT01`, `MRP-MAT02`, `MRP-MAT-03`), the workflow bridges master data governance, automated MRP Live replenishment, vendor quota allocation, background job scheduling, release strategy approvals, partial goods receipt reversals, invoice variance blocking, and financial accounting reconciliation.

### Core Capabilities Demonstrated
* **Automated Replenishment & Vendor Split:** Configured reorder-point planning (`VB` / `HB`), Source Lists (`ME01`), and a `70% / 30%` Quota Arrangement (`MEQ1`) between `METAL95` and `METAL9555`.
* **Root-Cause Troubleshooting (`ME59N` $\rightarrow$ `ME12`):** Diagnosed and resolved tax code configuration errors (`Message 06 750`) blocking automated PO conversion.
* **Control & Governance (`ME29N` & `MRBR`):** Enforced multi-step PO release approvals and resolved Three-Way Match quantity blocks triggered by a `100 PC` goods receipt reversal (`Movement 102`).
* **MM-FI Accounting Reconciliation (`FB03`):** Audited automatic G/L postings across Inventory (`BSX`), `GR/IR` Clearing, Vendor Subledger, and Input Tax (`VST`).
* **Supply Chain KPI Analytics:** Extracted live SAP reporting data (`ME23N`, `MB51`, `MMBE`, `ME2L`) into Excel to evaluate supplier **On-Time In-Full (OTIF)** performance.

---

## 2. End-to-End Process Architecture & T-Code Map

| Phase | Process Step | SAP T-Code / Movement | Key Configuration & Operational Output |
| :--- | :--- | :--- | :--- |
| **1. Master Data** | Material Master Setup | `MM01` | Activated `Autom. PO`, `Source List`, `MRP Type: VB` (ROP: `100`, Max: `300`), `Valuation Class: 3000` (`25,00 EUR`). |
| **2. Sourcing** | Info Record, Source List & Quota | `ME11`, `ME01`, `MEQ1` | Established vendor pricing and `70% METAL95` / `30% METAL9555` quota split. |
| **3. Planning** | MRP Live & Stock/Req. List | `MD01N`, `MD04` | Executed live MRP across 3 materials (`0` errors), auto-generating PR `0010002264` (`300 PC`). |
| **4. Automation** | Auto PO, Error Fix & Batch Job | `ME59N`, `ME12`, `SM36`, `SM37` | Resolved missing `Tax Code: V1` in Info Record `5300005035`; created PO `4500000202` and ran job `Z_AUTO_PO_MRP_1010`. |
| **5. Approval** | PO Release Strategy | `ME29N` | Cleared release block (`Release Strategy S1/SH`, Manager Code `MA` $\rightarrow$ `Released`). |
| **6. Logistics** | Goods Receipt & Partial Reversal | `MIGO` (`101` & `102`) | Posted GR `5000000415` (`300 PC` x 3 items), then executed a `100 PC` partial reversal (`102`) on `MRP-MAT01`. |
| **7. Finance** | Invoice Verification, Block & FI | `MIRO`, `MRBR`, `FB03` | Posted invoice (`8.925,00 EUR`), released quantity block (`Diff Qty: 100`), verified FI doc `5100000050`. |
| **8. Analytics** | PO History, Stock Audit & KPI | `ME23N`, `MB51`, `MMBE`, `ME2L` | Reconciled `200 PC` unrestricted vs. `100 PC` open on-order stock; built Excel OTIF dashboard (`89%` overall). |

---

## 3. Step-by-Step Execution & System Proof

### Phase 1: Master Data & Sourcing Configuration (`MM01`, `ME11`, `ME01`, `MEQ1`)
1. **Purchasing View (`MM01`):** Activated `Autom. PO` and `Source list` indicators for `MRP-MAT01` to enable touchless PR-to-PO conversion.
   ![MM01 Purchasing](SAP_P2P_CONTROL_TOWER/01_MM01_Purchasing_AutomPO_SourceList.png.jpeg)
2. **MRP 1 View (`MM01`):** Configured reorder-point planning (`MRP Type: VB`, `Reorder Point: 100 PC`) with replenish-to-maximum lot sizing (`Lot Size: HB`, `Maximum Stock Level: 300 PC`).
   ![MM01 MRP1](SAP_P2P_CONTROL_TOWER/02_MM01_MRP1_ReorderPoint_VB_HB.png.jpeg)
3. **Accounting 1 View (`MM01`):** Assigned `Valuation Class: 3000` (Raw Materials) and Moving Average Price control (`V` at `25,00 EUR`).
   ![MM01 Accounting1](SAP_P2P_CONTROL_TOWER/03_MM01_Accounting1_Valuation_3000.png.jpeg)
4. **Purchasing Info Record (`ME11`):** Created initial pricing condition (`25,00 EUR / PC`) for supplier `METAL95` in Purchasing Org `1010`.
   ![ME11 Info Record](SAP_P2P_CONTROL_TOWER/04_ME11_Create_InfoRecord_Initial.png.jpeg)
5. **Source List (`ME01`):** Registered `METAL95` and `METAL9555` with MRP relevance indicator `1`.
   ![ME01 Source List](SAP_P2P_CONTROL_TOWER/05_ME01_Maintain_Source_List.png.jpeg)
6. **Quota Arrangement (`MEQ1`):** Allocated `70%` order volume to `METAL95` and `30%` to `METAL9555`.
   ![MEQ1 Quota](SAP_P2P_CONTROL_TOWER/06_MEQ1_Maintain_Quota_Arrangement.png.jpeg)

---

### Phase 2: MRP Live, Exception Handling & Background Automation (`MD01N`, `MD04`, `ME59N`, `ME12`, `SM36`, `SM37`)
7. **MRP Live Execution (`MD01N`):** Executed planning run across 3 materials in `00:00:04` with `0` failed materials.
   ![MD01N Log](SAP_P2P_CONTROL_TOWER/07_MD01N_MRP_Live_Execution_Log.png.jpeg)
8. **Stock/Requirements List (`MD04`):** Confirmed automatic generation of Purchase Requisition `0010002264` for `300 PC` assigned to `METAL95`.
   ![MD04 PR](SAP_P2P_CONTROL_TOWER/08_MD04_Stock_Requirements_Auto_PR.png.jpeg)
9. **Exception Analysis (`ME59N`):** Initial automated PO run halted with error `Message 06 750` (*"In case of evaluated receipt settlement, please enter tax code"*).
   ![ME59N Error](SAP_P2P_CONTROL_TOWER/09_ME59N_Auto_PO_Error_Missing_TaxCode.png.jpeg)
10. **Root-Cause Resolution (`ME12`):** Updated Info Record `5300005035` with `Tax Code: V1` (19% Input Tax) and Purchasing Group `001`.
    ![ME12 Fix](SAP_P2P_CONTROL_TOWER/10_ME12_InfoRecord_Fix_TaxCode_V1.png.jpeg)
11. **Automated PO Creation (`ME59N`):** Re-executed `ME59N`, successfully converting all 3 requisitions (`10002264–10002266`) into Purchase Order **`4500000202`**.
    ![ME59N Success](SAP_P2P_CONTROL_TOWER/11_ME59N_Auto_PO_Success_4500000202.png.jpeg)
12. **Background Job Scheduling (`SM36`):** Defined and released batch job `Z_AUTO_PO_MRP_1010` to automate recurring MRP-to-PO runs.
    ![SM36 Job](SAP_P2P_CONTROL_TOWER/12_SM36_Schedule_Background_Job.png.jpeg)
13. **Job Monitoring (`SM37`):** Verified successful batch execution (`Status: Finished`, Duration: `25 sec`).
    ![SM37 Finished](SAP_P2P_CONTROL_TOWER/13_SM37_Background_Job_Finished.png.jpeg)

---

### Phase 3: Release Strategy, Logistics Execution & MM-FI Reconciliation (`ME29N`, `MIGO`, `MIRO`, `MRBR`, `FB03`)
14. **Release Control Validation (`MIGO`):** Attempted premature goods receipt against PO `4500000202`; system blocked posting (*"Purchasing document 4500000202 not yet released"*).
    ![MIGO Blocked](SAP_P2P_CONTROL_TOWER/14_MIGO_Blocked_PO_Not_Released.png.jpeg)
15. **PO Release Approval (`ME29N`):** Approved release code `MA (Manager)` under Release Strategy `S1/SH`, updating status to `G (Released)`.
    ![ME29N Released](SAP_P2P_CONTROL_TOWER/15_ME29N_PO_Release_Strategy_Approved.png.jpeg)
16. **Goods Receipt Posting (`MIGO - Movement 101`):** Posted Material Document **`5000000415`**, receiving `300 PC` each of `MRP-MAT01`, `MRP-MAT02`, and `MRP-MAT-03` into Storage Location `0001`.
    ![MIGO 101](SAP_P2P_CONTROL_TOWER/16_MIGO_101_Goods_Receipt_5000000415.png.jpeg)
17. **Partial Goods Receipt Reversal (`MIGO - Movement 102`):** Simulated a `100 PC` quality/short-delivery discrepancy on `MRP-MAT01` via reversal movement `102`.
    ![MIGO 102](SAP_P2P_CONTROL_TOWER/17_MIGO_102_GR_Reversal_100PC.png.jpeg)
18. **Incoming Invoice Verification (`MIRO`):** Entered vendor invoice `INV-METAL-95-01` for `300 PC` (`7.500,00 EUR` net + `1.425,00 EUR` tax = `8.925,00 EUR` gross).
    ![MIRO Invoice](SAP_P2P_CONTROL_TOWER/18_MIRO_Incoming_Invoice_Qty_Variance.png.jpeg)
19. **Blocked Invoice Release (`MRBR`):** Identified and released the Three-Way Match quantity block (`Difference Quantity: 100 PC`, Block Reason `Q`).
    ![MRBR Release](SAP_P2P_CONTROL_TOWER/19_MRBR_Release_Blocked_Invoices.png.jpeg)
20. **FI Accounting Document (`FB03`):** Audited Accounting Document **`5100000050`** confirming balanced G/L postings:
    * **Credit (`31`):** Vendor `METAL95` — `8.925,00- EUR`
    * **Debit (`86`):** `GR/IR` Clearing (`21120000`) — `7.500,00 EUR`
    * **Debit (`40`):** Input Tax `VST` (`12600000`) — `1.425,00 EUR`
    ![FB03 Accounting](SAP_P2P_CONTROL_TOWER/20_FB03_FI_Accounting_Document_5100000050.png.jpeg)

---

### Phase 4: Audit Reporting & Supplier OTIF KPI Analysis (`ME23N`, `MB51`, `MMBE`, `ME2L`)
21. **Purchase Order History (`ME23N`):** Verified net delivered quantity (`200 PC` / `5.000,00 EUR`) vs. invoiced quantity (`300 PC` / `7.500,00 EUR`).
    ![ME23N History](SAP_P2P_CONTROL_TOWER/21_ME23N_PO_History_GR_IR_Reconciliation.png.jpeg)
22. **Material Document List (`MB51`):** Audited full movement audit trail (`101` `+300 PC` and `102` `-100 PC`).
    ![MB51 Audit](SAP_P2P_CONTROL_TOWER/22_MB51_Material_Document_List_Audit.png.jpeg)
23. **Stock Overview (`MMBE`):** Confirmed `200,000 PC` in `Unrestricted-Use` stock and `100,000 PC` remaining in `On-Order Stock`.
    ![MMBE Stock](SAP_P2P_CONTROL_TOWER/23_MMBE_Stock_Overview_Unrestricted_OnOrder.png.jpeg)
24. **Open Purchase Orders by Vendor (`ME2L`):** Tracked remaining open delivery balance of `100 PC` (`2.500,00 EUR`) pending from `METAL95`.
    ![ME2L Open PO](SAP_P2P_CONTROL_TOWER/24_ME2L_Open_PO_Balance_Tracking.png.jpeg)
25. **Supplier Performance & OTIF Dashboard (Excel):** Consolidated SAP exports to measure On-Time In-Full (`OTIF %`) delivery performance across all three materials (`67%` on `MRP-MAT01`, `100%` on `MRP-MAT02` & `MRP-MAT-03`, **`89%` Overall OTIF**).
    ![Excel KPI](SAP_P2P_CONTROL_TOWER/25_Excel_KPI_Supplier_OTIF_Performance_Chart.png.jpeg)
