# Airbnb Dublin Market Analysis 🏠📊

## 📌 Project Overview

This project analyzes **Airbnb’s demand vs. supply dynamics in Dublin**, using a real-world style dataset from **StrataScratch** (based on Airbnb’s Data Science take-home assignment).

The goal is to help a new city manager in Dublin understand:

* What guests are searching for (demand)
* Which inquiries hosts tend to accept (supply)
* Where gaps exist between guest demand and host supply
* How to increase the number and quality of bookings

---

## 📂 Dataset Description

Two main datasets were provided:

1. **searches.tsv** → Guest search activity

   * Fields: search date, check-in/out dates, nights, guests, filters (price, room type, neighborhood), origin country
2. **contacts.tsv** → Host interaction with guest inquiries

   * Fields: guest ID, host ID, listing ID, inquiry/response/acceptance timestamps, check-in/out dates, guests, messages

---

## 🛠️ Tools & Libraries

* **Python (Jupyter Notebooks)**

  * `pandas` → Data cleaning, feature engineering
  * `matplotlib` / `seaborn` → Exploratory Data Analysis (EDA) visualizations
* **Tableau** → Interactive dashboard for storytelling and business insights

---

## 🔎 Analysis Approach

1. **Data Cleaning & Feature Engineering**

   * Created new fields: `lead_time_days`, `stay_length_days`, `party_size`, and filter usage flags
2. **Exploratory Data Analysis (EDA)**

   * Distribution of origin countries, nights searched, lead time, and party size
   * Funnel analysis: Inquiry → Reply → Acceptance → Booking
3. **Conversion Funnel**

   * Quantified drop-offs at each stage (92% replied, 46% accepted, 28% booked)
4. **Demand vs Supply Gap Analysis**

   * Compared normalized demand (searches) vs. supply (accepted inquiries) across:

     * Trip length
     * Party size
     * Check-in day of week
5. **Latency Metrics**

   * Avg reply time: **5h**
   * Avg acceptance time: **12h**
   * Avg booking finalization: **23h**

---

## 💡 Key Insights

* Only **28%** of inquiries result in bookings; biggest drop before acceptance
* **Solo travelers & 1-night stays underserved**, while **couples overserved**
* **Tue/Wed check-ins** underserved; weekends balanced
* Hosts reply quickly (\~5h) but acceptance delays (\~12h) slow down bookings

---

## ✅ Recommendations

* Recruit more **solo/private-room listings** and relax minimum nights
* Rebalance supply toward **short stays** and **3–5 guest groups**
* Encourage **midweek availability** (Tue/Wed)
* Promote **Instant Book / faster acceptance** to reduce latency

---

## 📊 Dashboard

An interactive Tableau dashboard showcasing these insights is available here:
👉 https://us-east-1.online.tableau.com/#/site/vinayakk-901d7ee8a6/views/AirbnbDemandSupplyGaps/AirbnbDublinAnalysis/d97dfd03-c796-4dda-8e7a-4dff863ac934/d6b92527-34e5-436a-ab64-1bd50909557f?:iid=1
