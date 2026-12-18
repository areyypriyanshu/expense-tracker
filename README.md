# 🪙 Expense Tracker (v1.5.0)

Built by [Priyanshu Mandal](https://areyypriyanshu.runs-on.dev), QA tester and developer in Mumbai.

A modern, minimalist, and intelligent expense-tracking application built for Android using Kotlin and Jetpack Compose. Designed with a focus on calm, scannable aesthetics and offline-first automation, the app streamlines expense management using smart features like SMS transaction syncing, budgets, recurring expenses, and analytics.

---

## 🆕 What's New in v1.5.0

A release focused on the interface: the same information, in less space, arranged so the state of the app is visible rather than hidden.

**The Add Expense form, rebuilt**
* The amount and the currency it is denominated in are now one control — tap the currency in the amount row to change it, instead of finding it under an expanded "More options" section.
* Category selection moved from a 4-wide grid of icon cards to the same chips used everywhere else in the app.
* **Save is pinned** to the bottom of the screen. It used to be the last item in a scroll, so an entry could not be completed without scrolling past the whole form — and with the keyboard up, that scroll was the only way to reach it.

**The trend chart's x-axis**
* A month names its two ends and stops. The axis used to draw every day it could fit and drop the rest, which produced `1 2 3 4 5 6 7 8 9 11 13 15 17 19 21 23 25` on a 27-day month — single-digit days a third of an inch apart, two-digit days twice that far apart, and the 10th and 12th missing entirely.
* Any day in between is one tap away, with its full date in the callout.
* Fixed a geometry bug that offset every axis label by the value-axis gutter, which is why the final column had no label at all.

**Dialogs and pickers, unified**
* One picker design across the app: title, a rule, one line per option, a check on the selection, a bounded list, and no buttons. It replaces the `ExposedDropdownMenuBox` that category and period pickers used, which drew a static choice to look like something you could type into and opened upward out of the form when the field sat low.
* The currency picker is now a single implementation shared by Add Expense, Settings, and Add Recurring. The Add Expense and Add Recurring copies were the older one — two-line rows and **only the first ten of fifteen currencies**, leaving BRL, KRW, MXN, RUB and ZAR unreachable.
* Delete confirmations replaced: one quiet dialog naming the exact item, with the destructive choice as the only filled thing on screen. Previously a full-width icon stack, a divider, and two equally-weighted text buttons.
* Add Budget and Add Recurring rebuilt as flat forms — no floating labels, a scrolling body, and pinned actions.

**Transactions filter**
* The category filter is a row of chips pinned under the search bar, always open. It used to be hidden behind a 44dp circle that expanded a card, so the only way to slice the list was invisible and nothing on screen said a filter was active once you had scrolled.

**Floating action buttons**
* All three are solid dark green again. They had been rendered at 60% opacity as a workaround for covering the list; the Home and Transactions buttons now get out of the way when the list moves instead, so a solid fill no longer hides content.

**Correctness**
* Receipt scanning no longer changes the currency. The OCR's guess could file a total read from one currency under another — a stray `$` or the word "EUR" anywhere in the image was enough. The scan fills the amount; the currency stays INR until the user changes it.
* Home and Analytics disagreed on "Daily Average" for the same month's total — one divided by 30, the other by the days elapsed, 11% apart. Both now use elapsed days.
* Reports printed money as a bare `4820.00`, ignoring the configured base currency.
* Removed a placeholder "Status: Active" from the Home summary card. It was a hardcoded string, not connected to any state, and nothing could ever change it.

---

## 🚀 Core Features

### 1. 📬 Automated UPI SMS Syncing
Automatically syncs transactions by parsing incoming transactional SMS messages (specifically tailored for Indian banking UPI formats).
* **First-Launch Setup Prompt:** On first app launch, users are guided to the UPI Auto-Sync setup screen if SMS permission has not been granted yet.
* **Local Parsing:** The `UpiSmsParser` uses regex patterns and keyword matchers to extract transaction type (debit/credit), amount, merchant, UPI ID, reference number, and date.
* **Background Sync:** Utilizing Jetpack **WorkManager**, a background worker (`UpiSyncWorker`) runs periodic sync cycles (every 6 hours) to automatically check new SMS notifications and log transactions.
* **Auto-Categorization:** Uses keyword heuristics (e.g., `swiggy` $\rightarrow$ "Food & Dining", `uber` $\rightarrow$ "Transportation") to group expenses.

### 2. 📊 Rich Charts & Analytics
Understand your spending patterns through clean, scannable visualizations.
* **Hand-drawn Charts:** The bar chart and category donut are drawn directly on a Compose `Canvas` (`SpendingBarChart`, `DonutChartSection` in `AnalyticsScreen`) rather than through a charting library. This keeps the visuals on the same palette as the rest of the app and avoids a charting dependency.
* **Honest axes:** The trend chart puts one column per day (or month) across the whole period, including days with no spending, and labels a value axis rounded to a readable step — so column height, position and the total at the top all mean the same thing.
* **A readable x-axis:** A month is up to 31 columns, and no phone-width axis can name all of them. Rather than draw what fits and drop the rest — which put single-digit days a third of an inch apart, two-digit days twice that far apart, and skipped days entirely in the gaps — the axis names where the period starts and ends, and every day in between is one tap away with its full date in the callout. Weeks and years fit whole and are still named in full.
* **Tap to inspect:** Tapping a bar or a donut segment lifts its exact value into a callout or the ring's centre; tapping again clears it.
* **Distinct category colours:** Swatches are assigned by rank, biggest category first, so no two segments of a chart can come out the same colour, and the donut's tail folds into one labelled "Other" slice rather than disappearing from the legend.
* **Calm Reveals:** The total, then the bars, then the donut animate in sequence off shared `MotionTokens` so the screen resolves top-to-bottom instead of everything moving at once.
* **Category Breakdown:** Aggregated spending charts that show where money goes over specified date ranges.

### 3. 🎯 Budgets & Threshold Alerts
Maintain budget control with non-intrusive notifications.
* **Flexible Budgets:** Set spending limits for specific categories or overall monthly budgets.
* **Smart Alerting:** Monitors spending and triggers alerts via `AlertService` when spending exceeds a custom threshold (default: 80%).
* **Income is not spend:** Every spend total excludes income rows. `Transaction.amount` is a positive magnitude for *both* directions — direction lives in the `isIncome` flag — so summing an unfiltered list folds credits into spend and can read as a multiple of the real figure. `SpendSummaryCalculator` (`domain/engine/`) is the single place this is decided, and the Today / This Week / This Month cards, the Dashboard, and the budget cards all agree because they use the same rule.
* **Nested windows, independent totals:** Today, This Week and This Month overlap by design — today counts toward all three — but each card is its own sum over its own window, never the sum of the others. Period boundaries start at midnight, so a transaction landing in the first seconds of a period is not dropped.

### 4. 🔄 Subscriptions & Recurring Outflows
Keep track of periodic bills, utilities, and memberships.
* **Recurring Rules:** Define transactions that repeat daily, weekly, monthly, or yearly.
* **Automated Processing:** Automatically inserts pending recurring expenses when they become due.

### 5. 💱 Multi-Currency Support
Logs international expenses with double-entry caching.
* **Dynamic Conversions:** Records both the original currency and a converted amount in the user's base currency.
* **Local Cache:** Stores conversion rates (`CurrencyRate`) locally to ensure conversion works fully offline.

### 6. 🧾 Receipt OCR Scanning
Scan physical receipts and bills using your camera to automatically extract transaction details.
* **ML Kit Text Recognition:** Uses Google ML Kit's on-device text recognition engine (`TextRecognition`) to extract raw text from receipt images — fully offline, no data leaves the device.
* **Smart Receipt Parsing:** The `ReceiptParser` analyses the extracted text to identify the total amount, merchant name, transaction date, and currency. It handles a wide range of receipt formats including Indian POS layouts, GST invoices, and restaurant bills.
* **Intelligent Total Detection:** Prioritises labelled totals in order (`Grand Total` → `Amount Due` → `Payable` → `Net Total` → `Total`) with exclusion rules to avoid picking up tax subtotals, item counts, or GST lines.
* **Merchant & Date Extraction:** Scores candidate merchant name lines based on position, capitalisation, and business suffix keywords. Detects dates in multiple formats (`DD/MM/YYYY`, `DD-MMM-YYYY`, ISO, etc.) with ambiguity flagging.
* **Currency is the user's, not the scanner's:** `ReceiptParser` still reports what currency it found (`₹`, `Rs.`, `INR`, `$`, `€`, `£`), but the scan does **not** apply it. A guess is only as good as a regex over the whole image, and a stray `$` or the word "EUR" on a receipt is enough to file a total read in one currency under another. The form's own currency stands — INR for a new entry, or whatever the user had already chosen — until they change it themselves.

### 7. 🤖 On-Device Finance Assistant
Ask plain-language questions about your finances without sending your data to a server.
* **Natural-Language Queries:** A local `IntentParser` recognizes questions about spending by period or category, individual transactions, income, balances, budgets, averages, and comparisons.
* **Actionable Answers:** The assistant can surface recent, highest, lowest, and threshold-based expenses; spending summaries; budget status; and month-, week-, year-, category-, or rolling-period comparisons.
* **Private by Design:** `ChatbotViewModel` answers queries directly from the locally stored Room data and the user's DataStore preferences. The chatbot uses no remote AI service.

---

## 🎨 Design Philosophy (`UI-SPEC`)

The user interface follows a specialized design contract outlined in [UI-SPEC.md](UI-SPEC.md):
* **Palette:** Calm, warm off-white surfaces (`#FAF8F2` background, `#FFFCF7` surface), deep green primary (`#0F3D34`), muted secondary blue (`#345E7D`), soft gold accent (`#DFAF3F`), and restricted status colors.
* **Shapes:** Clean, compact 8dp rounded corner cards for layouts, reserving circles strictly for icons and floating action buttons.
* **Elevation & Density:** Uses subtle borders and tonal surface overlays instead of heavy drop shadows. High visual density organizes financial data efficiently and cleanly.
* **Typography:** Bold fonts reserved for key monetary figures and screen headers; otherwise uses medium weights to maintain a calm hierarchy.
* **Motion:** Every duration, curve and reveal stagger comes from `MotionTokens` (`ui/theme/Motion.kt`) — calm easing that starts unhurried and settles without a hard stop, matched durations within a single gesture, tweens rather than springs on size changes, and full respect for the system "remove animations" setting.
* **One dialog language:** Modals are purpose-built in `ui/components/` rather than assembled from Material's `AlertDialog`. A picker (`OptionPickerDialog`, `CurrencyPickerDialog`) is a title, a hairline, one line per option with the selection marked, a bounded scrolling list and no buttons; a short form (`FormDialog`) is the same shell with flat labelled fields, a scrolling body and exactly one filled action. The point is that a control which cannot be typed into should not look like one, and a choice should not depend on a menu finding room above or below its anchor.

---

## 🛠️ Technology Stack

* **Language:** Kotlin (2.0.21)
* **UI Framework:** Jetpack Compose with the Kotlin Compose compiler plugin (2.0.21) and Material Design 3
* **Database:** Room (2.7.0) with Coroutines Flow for reactive updates
* **Local Settings:** Jetpack DataStore Preferences (1.0.0)
* **Background Processing:** Jetpack WorkManager (2.9.0)
* **Charting:** None — charts are drawn directly on a Compose `Canvas`. *(The `com.patrykandpatrick.vico` dependency is still declared in `app/build.gradle.kts` but is no longer referenced by any source file; it can be dropped.)*

---

## 📂 Architecture

The project is structured following clean coding guidelines and MVVM (Model-View-ViewModel):

```
app/src/main/java/com/expensetracker/
├── data/
│   ├── local/          # Room database and PreferencesManager (DataStore)
│   │   ├── dao/        # Room DAO declarations
│   │   └── datastore/  # DataStore-backed settings storage
│   ├── model/          # Room Entity definitions (Transaction, Budget, Category, etc.)
│   └── repository/     # Repositories facilitating data layer abstraction
├── domain/
│   ├── chatbot/        # Local natural-language intent parsing for the Finance Assistant
│   ├── engine/         # Heuristic engines (CategoryEngine, BudgetEngine, ReportEngine)
│   │                   #   + SpendSummaryCalculator (Today/Week/Month spend totals)
│   ├── model/          # Shared domain UI-state models and monetary helpers
│   └── util/           # Shared domain helpers (date handling)
├── services/
│   ├── alerts/         # Budget threshold warnings and notification services
│   ├── currency/       # Offline exchange rate caching and conversions
│   ├── export/         # CSV and file export services
│   ├── import/         # CSV parsing utilities
│   ├── insights/       # Automated spending insights generators
│   ├── receipt/        # On-device OCR and receipt-detail parsing
│   └── upisync/        # WorkManager background workers and SMS parsers
└── ui/
    ├── components/     # Reusable layout components, the shared dialog/picker family,
    │                   #   and the scroll-aware blur scrim
    ├── navigation/     # Jetpack Compose navigation configuration
    ├── screens/        # Feature screens (Dashboard, Transactions, Analytics, Budgets,
    │                   #   Recurring, Import, Reports, Assistant, UPI Sync, Settings)
    └── theme/          # Material 3 color, typography, and the shared MotionTokens system
```

The Compose UI follows a unidirectional MVVM flow: screens observe `StateFlow` from feature ViewModels, ViewModels coordinate repositories, domain engines, and services, and repositories persist data through Room and DataStore. The Finance Assistant is a feature of this same flow: `ChatbotScreen` → `ChatbotViewModel` → local `IntentParser`, repositories, and `BudgetEngine`.

---

## 🔒 Permissions Used

To support its offline-automation capabilities, the app requests the following Android runtime permissions:
* `android.permission.READ_SMS`: Required to parse UPI transactional SMS.
* `android.permission.POST_NOTIFICATIONS`: Required to tell the user when UPI transactions have been synced. Only a runtime permission on Android 13+ (API 33); below that it is granted at install time.
* `android.permission.CAMERA`: Required to scan receipts.

On first launch the app runs a short sequence of one-time prompts, each skippable:
1. **Notifications** — an in-app rationale, then the system dialog.
2. **UPI Auto-Sync** — sends the user to the setup screen to grant SMS access.

The notification prompt is asked exactly once: the choice is recorded when the prompt is *shown*, not when it is answered, and it is never repeated on a later launch. If the user declines, the way back is Android's own **Settings → Apps → Expense Tracker → Notifications**, which is where the platform sends everyone who has exhausted the two-denial limit anyway.

---

## 🌐 Website

A public site that presents the app and links to the APK hosted on GitHub Releases. It lives in [`web/`](web/) and is a separate Next.js project with its own `package.json`, so the Android build and the website build never interfere.

**Live at [trackmyxpense.in](https://www.trackmyxpense.in)**

```bash
cd web
pnpm install
pnpm dev          # http://localhost:3000
```

It is entirely static: no backend, no database, no file storage. Release data is read from the GitHub Releases API at build time, with a committed snapshot as the fallback if GitHub is unreachable. Deployment, publishing a new release, and re-capturing screenshots are documented in [`web/README.md`](web/README.md).

### Checks

```bash
cd web
pnpm test         # 43 unit tests, no network required
pnpm lint
pnpm typecheck
pnpm build
```

### Screenshots

The screenshots on the site are real captures from the emulator. They are committed under [`web/public/screens/`](web/public/screens/), so a fresh clone renders correctly without needing an emulator.

The app seeds its categories but no transactions, so a fresh install shows an empty dashboard. `pnpm seed` loads a month of realistic transactions into the emulator before capturing, dated relative to today so the figures stay correct when the month rolls over:

```bash
~/Library/Android/sdk/emulator/emulator -avd Pixel_10 -no-snapshot -no-boot-anim &
cd web
pnpm seed && pnpm capture
```

> **Note:** both scripts switch the emulator to three-button navigation for the run. With gesture navigation on, a tap near the bottom of the screen is read as a swipe towards home, which leaves the app's navigation bar untappable.

### Deploying

Push to `main` and Vercel rebuilds automatically. No manual step:

```bash
cd web
pnpm test && pnpm build     # catch problems before they reach production
cd ..
git add web .gitignore README.md
git commit -m "Describe the change"
git push                    # vercel deploys this in about a minute
```

---

## 🚀 Getting Started

### Prerequisites
* **Android Studio:** Ladybug | 2024.2.1 or newer. (The project uses Android Gradle Plugin 8.7.3, which Jellyfish / 2024.1.1 cannot build.)
* **JDK:** Version 17.
* **SDK:** Compile SDK 35, target SDK 34, minimum SDK 26 (Android 8.0).
* **Gradle:** 9.2.1, supplied by the checked-in wrapper — no local Gradle install needed.

### Build & Run
1. Clone this repository:
   ```bash
   git clone https://github.com/areyypriyanshu/expense-tracker.git
   ```
2. Open the project in Android Studio.
3. Allow Gradle to sync and download all dependencies.
4. Connect an Android device (or launch an emulator).
5. Build and run the `:app` configuration.

From the project root, the same checks can be run from a terminal:

```bash
./gradlew assembleDebug
./gradlew test
```

> **Test status:** `./gradlew test` runs 70 tests with 0 failures and 1 skipped.
>
> | Suite | Tests | Skipped |
> | --- | --- | --- |
> | `IntentParserTest` | 37 | — |
> | `ReceiptParserTest` | 25 | — |
> | `SpendSummaryCalculatorTest` | 7 | — |
> | `ReceiptDatasetEvaluationTest` | 1 | 1 |
>
> The one skip is `ReceiptDatasetEvaluationTest.evaluateDataset`: it evaluates the
> parser against `IndianReceiptDataset/` (100 labelled receipts), which is gitignored and
> supplied out of band. Drop that directory next to `app/` and the harness runs for real,
> reporting amount/merchant/currency/date accuracy against its thresholds.
>
> `SpendSummaryCalculatorTest` covers the summary-card totals and is the regression
> net for the "income counted as spend" bug — reverting the `isIncome` filter fails it.

---

## 📄 License

This repository does not currently include a license file.
