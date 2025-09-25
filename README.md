---

# 📊 Banking Dashboard – Power BI

## 🏦 Problem Statement

Develop a basic understanding of **risk analytics in banking and financial services** and analyze how data is used to minimize the risk of losing money while lending to customers.

---

## ✅ Solution

This project uses **Power BI dashboards** to help banks make data-driven decisions.

* Analyze loan repayment capability of customers.
* Track total deposits and loans.
* Understand client segmentation by income, occupation, nationality, and loyalty.
* Calculate **Loan-to-Deposit Ratio (LDR)** to assess liquidity risk.

---

## 📂 About Dataset

The dataset contains **bank and client details**, stored in multiple interlinked tables:

* **Banking Relationship**
* **Client-Banking**
* **Gender**
* **Investment Advisor**
* **Period**

**Key Columns Include:**
Client ID, Name, Age, Occupation, Nationality, Estimated Income, Bank Deposits, Loans, Checking & Saving Accounts, Foreign Currency Account, Properties Owned, Risk Weighting.

---

## 🧹 Data Cleaning & Transformation

* Created **Engagement Timeframe** → duration of client’s relationship with the bank.
* Created **Engagement Days** → `DATEDIFF(Joined Bank, TODAY(), DAY)`.
* Created **Income Band** → Categorized Estimated Income (`Low < 100k`, `Mid < 300k`, `High`).
* Created **Processing Fees** → based on Fee Structure (High = 5%, Medium = 3%, Low = 1%).

---

## 🧮 Calculated Measures (DAX)

* **Total Clients**

```DAX
Total Clients = DISTINCTCOUNT('Clients - Banking'[Client ID])
```

* **Total Loan**

```DAX
Total Loan = [Bank Loan] + [Business Lending] + [Credit Card Balance]
```

* **Bank Loan**

```DAX
Bank Loan = SUM('Clients - Banking'[Bank Loans])
```

* **Total Deposit**

```DAX
Total Deposit = [Bank Deposit] + [Savings Account] + [Foreign Currency Account] + [Checking Accounts]
```

* **Engagement Days**

```DAX
Engagement Days = DATEDIFF('Clients - Banking'[Joined Bank], TODAY(), DAY)
```

…and more measures for Business Lending, Checking Accounts, Saving Accounts, Foreign Currency Accounts, Processing Fees, etc.

---

## 📊 Dashboards

### 🔹 Loan Dashboard

* KPIs: Total Loan, Bank Loan, Business Lending, Credit Card Balance
* Visuals: Loans by Income Band, Banking Relationship, Occupation, Nationality

### 🔹 Deposit Dashboard

* KPIs: Total Deposit, Bank Deposit, Saving Accounts, Checking Accounts, Foreign Currency Accounts
* Visuals: Deposits by Income Band, Banking Relationship, Occupation, Nationality

### 🔹 Summary Dashboard

* KPIs: Total Loan, Total Deposit, Loan-to-Deposit Ratio (LDR = 1.16)
* Visuals: Loan vs Deposit by Relationship, Occupation, Nationality, Time Trend of Deposits

---

## 📌 Conclusion

* **Private Banks** dominate in both loans and deposits.
* **European clients** contribute the highest share of deposits and loans.
* **Loan-to-Deposit Ratio = 1.16**, showing loans exceed deposits, highlighting liquidity concerns.
* Occupation and nationality insights help in **targeted risk management and strategy building**.

---

## 🚀 Future Work

* Add predictive modeling for **loan default risk**.
* Integrate live banking transaction feeds.
* Expand to **real-time financial dashboards** with alerts.

---

