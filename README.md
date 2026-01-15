
# 📦 Xindus Console Balancer

**Priority Allotment & Dynamic Load Balancer**

The **Xindus Console Balancer** is a browser-based operational planning tool that dynamically assigns cargo shipments to airline consoles based on weight limits, benefit optimization, hub arrival dates, and TAT constraints. It supports manual overrides, drag-and-drop rebalancing, and Excel export for operations teams.

---

## 🚀 Key Features

* **Live Data Sync**

  * Pulls shipment data directly from a published Google Sheet (CSV).
  * One-click refresh.

* **Multi-Date Console Planning**

  * Add multiple flight dates.
  * Define number of consoles per date independently.

* **Smart Allocation Engine**

  * Prioritizes shipments by **benefit / airline weight ratio**.
  * Enforces:

    * Max airline weight per console
    * Minimum target weight
    * TAT buffer (days between hub arrival and flight date)

* **Manual Overrides**

  * Drag & drop shipments between consoles.
  * Dropdown-based reassignment.
  * Dedicated rollover (unassigned) area.

* **Operational Visibility**

  * Console-level KPIs:

    * Airline weight
    * Xindus weight
    * Benefit
    * Fill vs minimum target
  * Clear underweight / OK tagging.

* **Excel Export**

  * Generates an operational Excel file with:

    * Assigned console plan
    * Rollover (unassigned) cargo list

---

## 🧠 Allocation Logic (High Level)

1. **Load Data**

   * Fetches shipment records from Google Sheets (CSV).
   * Normalizes dates, weights, and benefit values.

2. **Sort Shipments**

   * Sorted by **Benefit ÷ Airline Chargeable Weight** (descending).

3. **Console Creation**

   * Consoles are generated per flight date based on user-defined counts.

4. **Eligibility Check**

   * A shipment can only be assigned if:

     * `0 ≤ (Flight Date − Hub Arrival Date) ≤ TAT Buffer`
     * Console weight does not exceed max limit.

5. **Round-Robin Distribution**

   * Ensures balanced fill across eligible consoles.

6. **Fallback**

   * Shipments that cannot be assigned go to **Rollover**.

---

## 📊 Input Data Requirements

The Google Sheet should contain (case-insensitive) columns matching one of the following:

### Required / Expected Columns

* **Shipment Code**

  * `Code`
* **Customer**

  * `Customer Name`
* **Hub Arrival Date**

  * `Date of hub arrival`
* **Weights**

  * `Airline chargeable weight`
  * `Xindus to Customer chargeable`
* **Benefit**

  * `Console benefit`

### Optional Columns

* `Gross weight`
* `Airline volumetric weight`
* `Zip / Pincode / Delivery Zip`

> Column names are flexible — the app auto-maps common variations.

---

## 🖥️ How to Use

### 1. Open the HTML File

* Works in any modern browser (Chrome recommended).
* No backend required.

### 2. Refresh Cargo Data

* Click **🔄 Refresh Cargo Data** to load shipments.

### 3. Add Flight Dates

* Select a date.
* Set number of consoles for each date.

### 4. Configure Constraints

* **Min Target (kg)** – desired minimum per console.
* **Max Limit (kg)** – hard upper limit.
* **TAT Buffer (days)** – max allowed delay from hub arrival.

### 5. Generate Plan

* Click **⚡ Generate Plan**.

### 6. Fine-Tune (Optional)

* Drag shipments between consoles.
* Use dropdowns to move shipments or send to rollover.

### 7. Download Excel

* Click **📊 Download Operational Excel**.

---

## 📁 Excel Output

### Sheet 1: **Operational Plan**

* Console ID
* Status (OK / UNDERWEIGHT)
* Fill rate
* Airline & Xindus weight totals
* Benefit
* Flight date
* Shipment codes
* Client list

### Sheet 2: **Rollover (Unassigned)**

* Shipment code
* Customer
* Hub arrival date
* Weights
* Benefit
* Destination ZIP

---

## 🧩 Tech Stack

* **HTML5 / CSS3**
* **Vanilla JavaScript**
* **PapaParse** – CSV parsing
* **SheetJS (xlsx)** – Excel export
* **Google Sheets (CSV publish)** – Data source

No frameworks, no backend, no build step.

---

## ⚠️ Notes & Limitations

* All calculations are **client-side**.
* Refreshing the page resets the plan.
* Ensure the Google Sheet is **publicly published as CSV**.
* Large datasets (5k+ rows) may impact browser performance.

---

## 🔧 Customization Ideas

* Console-specific weight limits
* ZIP / region-based grouping
* Priority customers
* Auto-fill to exact min target
* Save / reload plans via localStorage or backend

---

## 📌 Ownership

Built for **Xindus Operations & Planning Teams**
Designed to support fast, explainable, and manually controllable console planning.

---

