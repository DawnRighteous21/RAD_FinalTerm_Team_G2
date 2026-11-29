# 4.3.6 Testing Report — UC8: Prepare an Order and Mark It Ready

- **Author:** Lý Tín Hòa (524H0015)
- **Test Framework:** xUnit (.NET 10, `SaigonBite.OFDH.Tests/KitchenPrepTests.cs`) + Manual WPF UI Verification
- **Execution Date:** 2026-11-29
- **Suite Result:** 5/5 UC8 Automated Tests Passed in 0.91s (37/37 Total Solution Tests Passed in 1.2s)

## Automated Unit & Integration Test Cases

| Test ID | Test Method | Scenario / Precondition | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC-UC8-01 | `T09_GetKitchenQueue_ReturnsFifoOrder_AndConfirmLocksCustomerCancellation` | Insert `ORD-1004` (`Placed`) at `HUB-D1` after seeded `ORD-1002` and `ORD-1003`; load FIFO queue and confirm `ORD-1004` | Queue sorted FIFO (`ORD-1002`, `ORD-1003`, `ORD-1004`); confirming sets `ConfirmedByKitchen` and `IsCancellationLocked = true` | Passed (59 ms); queue returned in `order_date_time ASC` order and `ORD-1004` persisted as `ConfirmedByKitchen` | Pass |
| TC-UC8-02 | `T10_RejectOrder_BlocksEmptyOtherReason_AndPersistsValidRejectionWithRefund` | `ORD-1005` (`Placed`, `Card`, `Paid`) at `HUB-D1`; attempt reject with `"Other"` + blank/whitespace details, then retry with valid explanation | Blank/whitespace `"Other"` rejected with `ArgumentException`; valid explanation sets `Rejected`, `Refunded`, logs `failure_reason`, and decrements `HUB-D1` active orders | Passed (30 ms); blank/whitespace threw `ArgumentException`; valid retry persisted `Rejected` + `Refunded` and decremented `HUB-D1` count | Pass |
| TC-UC8-03 | `T11_ToggleHubMenuStock_UpdatesSqliteAvailabilityImmediately` | `ITEM-03` (`Tra Chanh`) active at `HUB-D1`; mark out of stock then restock | `MarkHubItemUnavailable` persists `is_available_in_stock = 0`; `RestockHubItem` restores `is_available_in_stock = 1` | Passed (15 ms); availability flags updated in `HubMenuItems` and verified on reload | Pass |
| TC-UC8-04 | `T12_StartPreparationAndMarkReady_PersistsTimestampsAndAlertsShipper` | Seeded `ORD-1002` (`ConfirmedByKitchen`, `SHP-02`) at `HUB-D1`; execute `StartPreparation` then `MarkOrderReady` | Transitions `ConfirmedByKitchen -> InPreparation -> ReadyForPickup`, persists `prep_started_at` and `ready_at`, and dispatches alert to `SHP-02` | Passed (15 ms); persisted `ReadyForPickup` with both timestamps in `Orders` and dispatched pickup alert to `SHP-02` | Pass |
| TC-UC8-05 | `StateGuards_BlockSkippingStepsOrRejectingConfirmedOrder` | `ORD-1002` in `ConfirmedByKitchen`; attempt `MarkOrderReady` directly or `RejectOrder` | Both illegal state transitions blocked with `InvalidOperationException` | Passed (6 ms); both calls threw `InvalidOperationException` without mutating DB state | Pass |

## Manual UI & Cross-UC Verification

| Check | Action | Expected Behavior | Status |
| :--- | :--- | :--- | :--- |
| Prep-to-Ready Lifecycle (`ORD-1002`) | Open `Kitchen Display (UC8)` on `HUB-D1`, select `ORD-1002`, click `Start Preparation`, then `Mark Order Ready` | Status updates `ConfirmedByKitchen -> InPreparation -> ReadyForPickup`, timestamps save, green alert logs for `SHP-02`, and confirmation toast displays | Pass |
| Shipper Handoff (UC8 → UC10) | Switch to `Shipper Delivery (UC10)` and select `SHP-02` after marking `ORD-1002` ready | `ORD-1002` appears immediately in `SHP-02` delivery queue as `ReadyForPickup` | Pass |
| Incoming Order Confirm & Reject Guard (`T-10`, UC3 → UC8) | Place new order on `HUB-D1` via UC3; in UC8 test `Other` with blank explanation (`Reject Order`), then retry with valid explanation (and verify `Confirm Order`) | Blank `"Other"` blocked by red toast (`T-10`); valid rejection removes order and decrements `HUB-D1` active count; confirming locks customer cancellation | Pass |
| Live Hub Menu Stock Toggle (`US-11`, UC8 → UC3) | Click `Mark Out of Stock` on `ITEM-03: Tra Chanh` at `HUB-D1`, verify UC3 menu for `HUB-D1`, then click `Restock Item` | Badge switches to red `Unavailable` and item disappears from UC3 customer menu; restocking restores `In Stock` immediately | Pass |
