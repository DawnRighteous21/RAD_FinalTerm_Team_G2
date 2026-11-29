# Test Report — UC1: Register Customer and Manage Addresses

- **Use Case:** UC1 (Report UC1) — Register Customer and Manage Addresses
- **Author:** Hà Dư Tuấn (`524H0134`)
- **Test Suite:** `src/SaigonBite.OFDH.Tests/CustomerRegistrationTests.cs`
- **Target Classes:** `CustomerRegistrationController`, `CustomerDAO`, `DeliveryAddressDAO`, `HubDAO`, `LocalCustomer`, `ForeignTourist`, `DeliveryAddress`
- **Result:** **6 / 6 Passed** (0 Failed, 0 Skipped)

---

## Execution Command

```powershell
dotnet test src/SaigonBite.OFDH.sln --filter "FullyQualifiedName~CustomerRegistrationTests"
```

---

## Test Case Results

| Report ID | xUnit Test Method | Post-Condition / Rule | Input / Steps | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T-01** | `T01_RegisterLocalCustomer_PersistsActiveProfileWithNullPassport` | `PC1.1` | Call `RegisterCustomer` (`Local`, name `Tran Minh Khoa`, email `khoa.local.test@saigonbite.vn`, VN phone `0909888777`, wallet `MoMo`, `passport = null`). | Creates `Active` `LocalCustomer`; SQLite stores VN phone and wallet with `passport_number IS NULL`. | Persisted `CUST-*` (`Local`, `Active`, `passport_number = NULL`). | **Pass** |
| **T-02** | `T02_RegisterForeignTourist_PersistsActiveProfileWithNullVnPhone` | `PC1.1` | Call `RegisterCustomer` (`Tourist`, name `Emily Carter`, email `emily.tourist.test@example.com`, passport `P9876543`, `Rex Hotel Saigon` Rm `1204`, `vnPhone = null`). | Creates `Active` `ForeignTourist`; SQLite stores passport/hotel fields with `vn_phone_number IS NULL`. | Persisted `ForeignTourist` (`Active`, `vn_phone_number = NULL`, `preferred_local_wallet = NULL`). | **Pass** |
| **T-03** | `RegisterCustomer_RejectsDuplicateEmailPhoneOrPassport` | `E1.1` | Seed one Local and one Tourist account, then retry with duplicate email (`dup.local@test.vn`), duplicate VN phone (`0909111222`), and duplicate passport (`AB123456`). | All three duplicate registration attempts throw `InvalidOperationException`. | Threw `InvalidOperationException` on all 3 duplicate checks. | **Pass** |
| **T-04** | `T03_AddDeliveryAddress_Within7KmIsVerified_AndBeyond7KmIsOutOfRange` | `PC1.2`, `E1.2` | Add `123 Nguyen Hue, District 1` (≤ 7.0 km) and `99 Tinh Lo 8, Cu Chi` (> 7.0 km) for a registered customer. | District 1 saved as `Verified`; Cu Chi saved as `OutOfRange`; both returned by `GetAddressesByCustomer`. | Both persisted with exact `Verified` and `OutOfRange` statuses. | **Pass** |
| **T-05** | `T04_UpdateAddressRecalculatesStatus_AndArchiveSoftDeletesAddress` | `PC1.3` | Add `OutOfRange` Cu Chi address, call `UpdateOrArchiveAddress("UPDATE")` to `45 Le Loi, District 1`, then call `UpdateOrArchiveAddress("ARCHIVE")`. | Update recalculates distance ≤ 7.0 km and sets `Verified`; archive soft-deletes to `Archived` with `IsDefault = false`. | Status transitioned `OutOfRange` → `Verified` → `Archived` in SQLite. | **Pass** |
| **T-06** | `T04_ArchiveAddress_BlockedWhenAttachedToActiveOrder` | `PC1.3` | Insert active order `ORD-ACT-01` (`InPreparation`) referencing a `Verified` address, then call `UpdateOrArchiveAddress("ARCHIVE")`. | Archiving blocked with `InvalidOperationException`; address status remains `Verified`. | Threw `InvalidOperationException`; address remained `Verified`. | **Pass** |

---

## Test Environment & Isolation

Each test initializes a fresh, isolated temporary SQLite database via `DatabaseConnection.InitializeSchema()` (executing `03_Shared_Models_Section_IV/SQL/01_create_tables.sql` and `02_seed_data.sql`) and removes the temporary database file on `Dispose()`.
