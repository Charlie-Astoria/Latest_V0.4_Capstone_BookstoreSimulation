# Demo Salvage Patch Report (Unity 6.3 LTS)

## Scope
Applied low-risk runtime fixes to preserve the bookstore demo loop while improving PC modularity, delivery resilience, bookkeeping visibility, and hold/interaction robustness.

## Changed / Added Files

### Added
- `Assets/Scripts/Services/BookkeepingService.cs`
  - Lightweight daily totals + bounded ledger entries.
  - API: `RecordSale`, `RecordPurchase`, `RecordExpense`, `GetRecentEntries`.
- `Assets/Scripts/Products/BoxRegistry.cs`
  - Legacy-safe box resolver from `Resources/Boxes`.
  - Provides normalized key lookup and default fallback box.
- `Assets/Scripts/UI/PC/PCMonitorHub.cs`
  - Thin monitor open/close hub used by `PC`.

### Updated
- `Assets/Scripts/Store/PC.cs`
  - Uses `PCMonitorHub` first, with safe fallback to `UIManager.PCMonitor`.
  - Records purchases into `BookkeepingService` on PC checkout.
  - Delivery box resolution order hardened:
    1) explicit `Product.Box`
    2) legacy key lookup (`BoxRegistry`)
    3) default fallback box
    4) safe placeholder spawn + one-time warning
  - Delivery placement improved with radial free-spot search and elevated fallback.
- `Assets/Scripts/Data/DataManager.cs`
  - Saved box restore no longer hard-crashes on missing legacy names.
  - Uses `BoxRegistry` fallback and logs warning instead of failing.
- `Assets/Scripts/CheckoutSystem/CheckoutCounter.cs`
  - Records sales in bookkeeping for cash/card/cashier completion paths.
- `Assets/Scripts/Finance/FinanceManager.cs`
  - Records expenses for overdue charges, bill payments, and pay-all flows.
- `Assets/Scripts/UI/PC/Apps/PCBookkeepingAppController.cs`
  - Reads totals from `BookkeepingService` and shows recent ledger lines.
  - Added `IDisposable` and event cleanup.
- `Assets/Scripts/UI/PC/PCMonitor.cs`
  - Disposes bookkeeping controller on destroy.
- `Assets/Scripts/ProductContainer/Box.cs`
  - Added held-state failsafe cleanup in `OnDisable`/`OnDestroy`.
  - Added desync timer (>0.25s) auto-release for invalid holding state.
- `Assets/Scripts/PlayerController.cs`
  - Added holding-state failsafe:
    - if player state is `Holding` but no held object for >0.25s, auto-recover.
- `Assets/Scripts/Services/InventoryService.cs`
  - Added `OnChanged` alias event mapped to existing `OnInventoryChanged`.
- `Assembly-CSharp.csproj`
  - Included new runtime scripts for editor/VS visibility.

## Requirement Mapping
- **Core loop safety**: delivery/restore/hold-state failure paths now degrade safely instead of blocking flow.
- **Streamlined modular PC**: `PCMonitorHub` added; app controllers remain separated (`Market`, `Inventory`, `Finance/Bookkeeping`).
- **Lightweight inventory/bookkeeping**: inventory API retained; bookkeeping service added with bounded memory.
- **Reliable box pipeline**: fallback resolution + restore safeguards + placeholder delivery path.
- **Delivery robustness**: overlap-safe spawn offsets + radial search + elevated fallback.
- **Interaction robustness**: hold/throw stuck-state failsafes in both box and player layers.

## Inspector / Wiring Steps
1. Ensure one `BookkeepingService` exists in scene startup hierarchy (or bootstrap object).
2. Add `PCMonitorHub` to a persistent object (or PC object) and optionally assign `monitor`.
3. In `PC` component, assign `Monitor Hub` field (optional; auto-discovery fallback exists).
4. Keep existing `UIManager -> PCMonitor` reference.

## 5-Minute Demo Sanity Checklist
1. Start day, open PC, verify only intended tabs for capstone mode (Market, Inventory, Finance/Bookkeeping path).
2. Order products from Market, wait delivery timer, confirm box spawns even if a product has bad box refs.
3. Restock shelves from delivered boxes; verify no hard errors during placement.
4. Complete at least 1 checkout; confirm money increases and bookkeeping updates.
5. Pick up/throw/place boxes repeatedly; verify player never remains stuck in Holding state.
6. Move shelving unit and confirm shelf content stabilization still works (no persistent floating leftovers).

## Notes
- `dotnet build` in this environment still returns `Build FAILED` with no diagnostics (0 warnings / 0 errors), so final compile verification should be done in Unity Editor Console.
