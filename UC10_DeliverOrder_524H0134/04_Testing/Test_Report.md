# Test Report — UC10: Deliver an Order

- **Use Case:** UC10 (Report UC4) — Deliver an Order
- **Author:** Hà Dư Tuấn (`524H0134`)
- **Test Suite:** `src/SaigonBite.OFDH.Tests/DeliveryFulfilmentTests.cs`
- **Target Classes:** `DeliveryFulfilmentController`, `OrderDAO`, `ShipperDAO`, `HubDAO`, `Order`, `Shipper`, `Hub`
- **Result:** **5 / 5 Passed** (0 Failed, 0 Skipped)

---

## Execution Command

```powershell
dotnet test src/SaigonBite.OFDH.sln --filter "FullyQualifiedName~DeliveryFulfilmentTests"
```

---

## Test Case Results

| Report ID | xUnit Test Method | Post-Condition / Rule | Input / Steps | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T-20** | `T13_AcceptAndConfirmPickup_UpdatesOrderToPickedUpAndShipperToOnDelivery` | `PC4.1` | Seed a `ReadyForPickup` order; call `AcceptDeliveryTask` followed by `ConfirmOrderPickup`. | Shipper transitions `Available` → `AssignedToOrder` → `OnDelivery`; order transitions to `PickedUp` with `ShipperId` bound. | Persisted `OrderStatus = PickedUp` and `AvailabilityStatus = OnDelivery` in SQLite. | **Pass** |
| **T-21** | `T14_ConfirmCashCollected_BlocksMismatchAndUpdatesCashLedgerOnExactAmount` | `PC4.2` | On a `155,000 VND` COD order (`PickedUp`), call `ConfirmCashCollected` with `140,000` (wrong), then `155,000` (exact). | Mismatch throws `InvalidOperationException` (`PendingCOD`, `CashOnHand = 0`); exact amount sets `PaidCOD` and `CashOnHand = 155,000`. | Wrong amount rejected; exact amount updated `PaidCOD` and cash ledger to `155,000 VND`. | **Pass** |
| **T-22** | `DeliveryGuards_BlockUnpaidCodCompletionAndPickupOfNonReadyOrder` | `PC4.1`, `PC4.2` | (1) Call `ConfirmOrderPickup` on an `InPreparation` order; (2) Call `ConfirmDeliverySuccess` on a `PickedUp` COD order still in `PendingCOD`. | Both invalid transitions throw `InvalidOperationException`; COD order remains `PickedUp`. | Both state guards threw `InvalidOperationException`; status remained `PickedUp`. | **Pass** |
| **T-23** | `ConfirmDeliverySuccess_MarksDeliveredReleasesShipperAndDecrementsHubWorkload` | `PC4.1`, `PC4.4` | Seed order at hub with `6` active orders; accept, pick up, collect exact `155,000 VND` COD, then call `ConfirmDeliverySuccess`. | Order becomes `Delivered` with `DeliveredAt` logged; shipper becomes `Available` (`CashOnHand = 155,000`); hub active orders decrement `6` → `5`. | Verified `Delivered`, `DeliveredAt` populated, shipper `Available`, and hub count `5`. | **Pass** |
| **T-24** | `T15_ReportDeliveryFailure_EnforcesGuardRulesAndUpdatesOrderShipperAndHub` | `PC4.3`, `PC4.4`, `E4.1` | Seed `PickedUp` order at hub with `4` active orders; call `ReportDeliveryFailure` with `3 calls / 4 mins` and `2 calls / 15 mins` (blocked), then `3 calls / 10 mins` (`CustomerNoAnswer`). | Sub-threshold calls throw `InvalidOperationException`; valid call sets `DeliveryFailed` with reason, releases shipper to `Available`, and decrements hub `4` → `3`. | Guards enforced; valid call persisted `DeliveryFailed`, `CustomerNoAnswer`, and hub count `3`. | **Pass** |

---

## Test Environment & Isolation

Each test creates an isolated temporary SQLite database via `DatabaseConnection.InitializeSchema()` (`01_create_tables.sql` and `02_seed_data.sql`), seeds a self-contained customer, address, shipper, and order scenario, verifies persistence across `Orders`, `Shippers`, and `Hubs`, and deletes the temporary database on `Dispose()`.
