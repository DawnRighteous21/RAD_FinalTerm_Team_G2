# 4.3.6 Testing Report — UC16: Produce Management Reports

- **Author:** Lý Tín Hòa (524H0015)
- **Test Framework:** xUnit (.NET 10, `SaigonBite.OFDH.Tests/ReportingTests.cs`) + Manual WPF UI Verification
- **Execution Date:** 2026-11-29
- **Suite Result:** 5/5 UC16 Automated Tests Passed in 4.39s (37/37 Total Solution Tests Passed in 1.1s)

## Automated Unit & Integration Test Cases

| Test ID | Test Method | Scenario / Precondition | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC-UC16-01 | `T21_SalesByBrand_IncludesDeliveredMinusRefunds_ExcludesCancelledAndFailed` | Seed `HUB-D1` with 2 Paid `Delivered` orders (350,000 VND), 1 `Refunded` `Delivered` order (50,000 VND), 1 `Cancelled` order (180,000 VND), and 1 `DeliveryFailed` order (120,000 VND) on `2026-11-22`; generate `SalesByBrand` report | Net revenue = `350,000 VND` (Delivered minus refunds; Cancelled/Failed excluded), 3 delivered orders, 2 excluded (300,000 VND), avg delivery time `30.0 mins`; snapshot persisted in `ManagementReports` & `ReportHubs` | Passed (26 ms); computed exact `350,000 VND` net revenue, 3 delivered, 2 excluded, `30.0 mins` avg, and persisted `Generated` snapshot | Pass |
| TC-UC16-02 | `T22_HubWorkload_ComputesPeakHubUtilizationAcrossHubs` | Generate `HubWorkload` across `All Hubs` (`HUB-D1`, `HUB-D3`, `HUB-D7` at `15/15 Busy`) for `2026-11-01` to `2026-11-30` | `PeakHubUtilizationPct == 100.0%`, peak summary flags `HUB-D7`, all 3 hubs linked in `ReportHubs`, and `HUB-D7` row carries busy warning | Passed (13 ms); reported `100.0%` peak utilization on `HUB-D7`, linked all 3 hubs, and flagged warning | Pass |
| TC-UC16-03 | `T23_DeliveryPerformance_ExcludesUncollectedFailedCodFromCollectedCash` | Seed `SHP-02` at `HUB-D1` on `2026-11-23` with 1 `Delivered` `PaidCOD` order (`140,000 VND`) and 1 `DeliveryFailed` `PendingCOD` order (`95,000 VND`); generate `DeliveryPerformance` report | Completion rate = `50.0%`; `SHP-02` `CollectedCodText == "140,000 VND"` (invariant formatting) with uncollected Failed COD explicitly excluded | Passed (15 ms); completion rate `50.0%` and `SHP-02` collected COD matched `"140,000 VND"` across locales | Pass |
| TC-UC16-04 | `T24_GenerateReport_StartDateAfterEndDate_ThrowsArgumentException` | Attempt `GenerateReport` with `StartDate = "2026-11-25"` > `EndDate = "2026-11-20"` | Blocked with `ArgumentException`; no row persisted in `ManagementReports` | Passed (5 ms); threw `ArgumentException` and `ManagementReports` remained empty | Pass |
| TC-UC16-05 | `ReportLifecycle_ExportPdfCsvAndArchive_PersistsStatusAndBlocksExportWhenArchived` | Generate report, export `PDF`, export `CSV`, archive report, then attempt another `PDF` export | Creates valid `.pdf` and `.csv` files, transitions SQLite status `Generated -> Exported -> Archived`, and throws `InvalidOperationException` when exporting an archived report | Passed (1 s); generated both files, persisted status transitions in SQLite, and blocked post-archive export | Pass |

## Manual UI & Cross-UC Verification

| Check | Action | Expected Behavior | Status |
| :--- | :--- | :--- | :--- |
| Report Generation, KPIs & Visual Chart (`SalesByBrand` / `HubWorkload`) | Open `Reports (UC16)`, inspect initial `SalesByBrand` KPIs and bar chart, then switch to `HubWorkload` / `DeliveryPerformance` with Hub and Brand filters and click `Generate Report` | KPI cards, breakdown tables, and rounded brand revenue bar chart update dynamically from SQLite with accurate totals and hub utilization | Pass |
| Date Validation Guard (`T-24`) & Locale/Date Format Handling | Submit `2026-11-25` to `2026-11-20` (invalid), then submit `01/11/2026` to `30/11/2026` (`DD/MM/YYYY`) | Invalid range blocked with red validation strip and error toast; `DD/MM/YYYY` parses cleanly to ISO SQLite range and formats currency invariantly (`125,000 VND`) | Pass |
| Report Lifecycle (`Generated → Exported → Archived`) | Click `Export PDF`, then `Export CSV`, then `Archive` on a generated report | Status badges transition `Generated -> Exported -> Archived`, `.pdf` and `.csv` files write to `Exports/`, and action buttons disable once archived | Pass |
| Cross-UC Live Analytics & COD Sync (`UC10 → UC16`) | Complete `ORD-1003` (`COD`, `155,000 VND`) for `SHP-01` in `Shipper Delivery (UC10)`, then regenerate `Reports (UC16)` across `All Hubs` | `Total Net Revenue` rises from `125,000` to `280,000 VND`, `Total Delivered Orders` updates to `2`, and `SHP-01` `Collected COD` updates to `280,000 VND` | Pass |
