# SwiftDispatchFX

Smart campus/city delivery and fleet management desktop application built with **Java & JavaFX** for **SWENG3101 — Object Oriented Programming** (Software Engineering Department, AASTU, 2026/27).

> Tailored for local Addis Ababa / AASTU delivery zones (`AASTU Gate`, `Bole`, `CMC`, `Piassa`, `Kality`, `Megenagna`) using **ETB** pricing.

---

## Features
- **Order Creation:** Register customers, parcels (`Standard`, `Fragile`, `Cold-Chain`), weight, distance, and priority tier (`STANDARD`, `EXPRESS`, `URGENT`).
- **Polymorphic Auto-Dispatch:** Automatically assigns the cheapest available vehicle (`Bicycle`, `Motorbike`, `ElectricVan`, `DeliveryDrone`) that can carry the order.
- **Electric Fleet Management:** Only `ElectricVan` and `DeliveryDrone` implement `Rechargeable`; operators can monitor battery levels and recharge all electric vehicles at once.
- **Order Tracking & Status Lifecycle:** Search by tracking code (`SDX-xxxx`), filter by status, and advance orders through `PENDING → ASSIGNED → IN_TRANSIT → DELIVERED` (or `CANCELLED`).
- **Validation & Custom Exceptions:** Handles invalid inputs and business-rule violations gracefully with JavaFX `Alert` dialogs (`OverweightParcelException`, `NoAvailableVehicleException`, `InvalidTrackingCodeException`, `InsufficientBatteryException`, `InvalidOrderDataException`).
- **Live KPIs & Report Export:** Displays total orders, delivered count, available vehicles, and revenue in ETB, with optional `.txt` daily report export.
- **External JavaFX CSS Theme:** Clean styling via `resources/styles.css`.

---

## Tech Stack
- **Language:** Java
- **GUI:** JavaFX (Layouts, Controls, Events, `Alert`, CSS)
- **Version Control:** Git & GitHub (feature branches + Pull Requests)

---

## Project Structure
```text
SwiftDispatchFX/
├── .gitignore
├── README.md                           # Member 1 (Lead)
├── resources/
│   ├── styles.css                      # Member 6 (CSS theme)
│   └── icons/                          # Member 6 (optional vehicle icons)
└── src/
    └── dispatch/
        ├── Main.java                   # Member 1 (console smoke test)
        ├── interfaces/                 # Member 4 (Dispatchable, Trackable, Insurable, Rechargeable)
        ├── exceptions/                 # Member 4 (SwiftDispatchException + 5 subclasses)
        ├── rules/                      # Member 4 (OrderValidator)
        ├── fleet/                      # Member 2 (VehicleStatus, Vehicle, Bicycle, Motorbike, ElectricVan, DeliveryDrone)
        ├── items/                      # Member 3 (ShippableItem, Parcel, FragileParcel, ColdChainParcel)
        ├── orders/                     # Member 3 (Customer, PriorityTier, OrderStatus, Order)
        ├── service/                    # Member 1 (FleetManager, DispatchService, SampleDataLoader)
        ├── analytics/                  # Member 6 (RevenueCalculator)
        ├── ui/                         # Member 5 (SwiftDispatchApp, DashboardPane, OrderFormPane, TrackerPane, FleetPane)
        └── test/                       # Member 6 (DispatchTester)
```

---

## Team Members & Roles

| # | Name | Student ID | Role | Owned Package(s) / Folders | Git Branch |
|---|---|---|---|---|---|
| 1 | *Team Lead (Fill in)* | *ID* | Repo Owner, Dispatch Service & README | `dispatch.service`, `Main.java`, `README.md`, `.gitignore` | `feat/dispatch-service` |
| 2 | *Member 2* | *ID* | Fleet & Vehicle Hierarchy | `dispatch.fleet` | `feat/fleet-vehicles` |
| 3 | *Member 3* | *ID* | Items, Customers & Orders | `dispatch.items`, `dispatch.orders` | `feat/items-orders` |
| 4 | *Member 4* | *ID* | Interfaces, Exceptions & Rules | `dispatch.interfaces`, `dispatch.exceptions`, `dispatch.rules` | `feat/contracts-exceptions` |
| 5 | *Member 5* | *ID* | JavaFX Dashboard & Events | `dispatch.ui` | `feat/ui-dashboard` |
| 6 | *Member 6* | *ID* | Analytics, CSS Theme, QA & UML | `dispatch.analytics`, `dispatch.test`, `resources/` | `feat/analytics-style-qa` |

---

## Git & GitHub Workflow
1. **Never push directly to `main`.** Always work on your own `feat/*` branch.
2. Pull the latest `main` before starting new work:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feat/<your-branch>
   ```
3. Only edit files inside your assigned package(s)/folder(s).
4. Commit small changes, push your branch, and open a **Pull Request (PR)** targeting `main`.
5. **Recommended merge order:**
   `M4 (PR #1: interfaces & exceptions)` → `M2 (fleet)` & `M3 (items/orders)` → `M1 (service)` → `M4 (OrderValidator)` → `M6 (analytics)` → `M5 (ui)` → `M6 (CSS, QA & UML)`.

---

## How to Compile & Run

### Console Smoke Test (No JavaFX Required)
```powershell
javac -d out (Get-ChildItem -Recurse -Filter *.java src | ForEach-Object FullName)
java -cp out dispatch.Main
```

### JavaFX Desktop App *(update `<PATH_TO_JAVAFX_LIB>` to your JavaFX SDK `lib` folder)*
```powershell
javac --module-path "<PATH_TO_JAVAFX_LIB>" --add-modules javafx.controls -d out (Get-ChildItem -Recurse -Filter *.java src | ForEach-Object FullName)
java --module-path "<PATH_TO_JAVAFX_LIB>" --add-modules javafx.controls -cp out dispatch.ui.SwiftDispatchApp
```

*(You can also open the project directly in IntelliJ IDEA, Eclipse, NetBeans, or VS Code with the JavaFX SDK configured.)*

---

## SWENG3101 OOP Concepts Demonstrated
- **Chapter 1:** Problem-solving design & all four A-PIE pillars
- **Chapter 2:** `Random`, `String` search/filtering, `Math.round()`, `ArrayList`, `switch`
- **Chapter 3:** Access modifiers, `static`/`final`, constructors, `this`, getters/setters, user-defined packages
- **Chapter 4:** Abstract classes, multi-level inheritance (`ShippableItem → Parcel → FragileParcel / ColdChainParcel`), interfaces (`Rechargeable` only on electric vehicles), composition (`Order` *has-a* `Customer`, `ShippableItem`, `Vehicle`)
- **Chapter 5:** Runtime polymorphism (`findBestVehicle()`, `calculateDeliveryFee()`, `getHandlingSurcharge()`) & safe `instanceof` downcasting
- **Chapter 6:** Checked custom exception hierarchy (`SwiftDispatchException` + 5 subclasses), `try/catch/finally`, `throw/throws`, `IOException`
- **Chapter 7:** JavaFX lifecycle (`init`, `start`, `stop`), layout panes, UI controls, event handling, `Alert` dialogs, external CSS (`styles.css`)
