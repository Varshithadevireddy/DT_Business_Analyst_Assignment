Task 1: Clinic Inventory Statistical Audit

**Understanding the problem**
In a busy clinic environment, inventory errors do not usually occur due to fraud or negligence, but due to manual entry, pressure to complete tasks in time, and human fatigue. Since medicines are manually entered and not barcoded, the goal is **not perfect reconciliation**, but **early detection of error patterns** that can be corrected before they turn into revenue leakage or staff-doctor conflicts.

### 1. Where Inventory Errors Are Most Likely to Occur
**a. During Sales Entry**
* Wrong medicine selected due to similar names
* if Quantity entered is incorrect 
* Sales entered late or forgotten during peak OPD hours

**b. During Purchase Entry**
* Partial entry of supplier invoices
* Free strips or bonus stock not entered
* Delayed GRN entry leading to temporary mismatch

**c. Physical Stock Handling**

* Loose strips dispensed
* Expired or damaged stock not written off
* Emergency dispensing without immediate system entry

**d. Human Factors**

* High patient load periods
* Shift changes
* New or temporary staff

These are realistic, everyday conditions inside small clinics.

### 2. Daily Statistical / Randomized Micro-Audits

The following micro-audits are designed to run daily with minimal effort:

#### Audit 1: High-Velocity Medicine Drift Check

* Identify top 10 fast-moving medicines
* Calculate expected closing stock:

  * Opening + Purchases – Sales
* Flag variance beyond ±3–5%

**Why it works:** Fast-moving items contribute most to revenue leakage. Small daily drifts indicate systemic errors.

---

#### Audit 2: Random SKU Physical Count (Lottery Method)

* System randomly selects 3–5 medicines daily
* Staff physically counts stock
* Compare with system balance

**Why it works:** Randomness improves compliance as staff cannot predict which items will be checked.

---

#### Audit 3: Time-Based Error Pattern Check

* Compare sales entries during peak OPD hours vs non-peak hours
* Look for abnormal dips or spikes

**Why it works:** Entry errors increase under pressure. This identifies stress-related patterns without blaming individuals.

---

#### Audit 4: Negative / Zero Stock Alerts

* Flag cases where:

  * Stock becomes negative
  * Sales occur when system stock is zero

**Why it works:** Indicates delayed entries or missed billing events.


### 3. Impact on SOP Discipline and Staff Behavior

* Creates a **non-punitive early warning system**
* Encourages timely data entry
* Reduces end-of-month reconciliation stress
* Improves transparency and trust between staff and doctor

Overall, the system focuses on **behavioral compliance**, not fault-finding.
