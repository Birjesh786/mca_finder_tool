# 🏦 MCA Detection Tool
### Merchant Cash Advance Intelligence from Bank Statements  
**Privacy-First | Underwriting-Grade | No Third-Party APIs**

---

## 📌 Overview

The **MCA Detection Tool** is a fintech-focused application designed to detect and analyze  
**Merchant Cash Advance (MCA)** activity directly from bank statements.

The tool helps identify hidden MCA liabilities that are usually missed during manual bank
statement reviews. All processing is done **locally**, ensuring **complete data privacy**.

---

## 🎯 Why This Tool Exists

Merchant Cash Advances are high-risk financial products:

- Repayments are hidden as ACH / ECS / auto-debits  
- Deductions often happen **daily**, impacting cash flow  
- New MCAs frequently start **mid-month** to hide their full impact  
- Multiple MCAs (stacking) increase default risk  

Traditional bank statement analysis often fails to detect these risks.

👉 This tool was built to solve this exact underwriting problem.

---

## 🧠 What This Tool Does

The tool performs **end-to-end MCA intelligence analysis** from bank statements:

### 1️⃣ MCA Lender Detection
- Identifies known MCA / alternative lenders
- Uses alias-based matching on cleaned transaction descriptions
- Works even when lender names are masked

Examples:
- Kapitus  
- United First Capital  
- Coconut Funding  
- OnDeck  
- BlueVine  

---

### 2️⃣ Deduction Pattern Analysis
Once an MCA is detected, the tool determines:
- Daily deduction
- Weekly deduction
- Monthly deduction  

It also calculates the **average deduction amount**, which reflects cash-flow pressure.

---

### 3️⃣ Advance (Lump-Sum) Amount Detection
Every MCA starts with a **one-time advance credit**.

The tool:
- Locates large credits before deductions begin
- Identifies the most likely advance amount
- Captures the advance date and amount

This is a critical underwriting signal.

---

### 4️⃣ Mid-Month & Close-Start Risk Analysis
The tool checks **when MCA deductions started**:
- Mid-month start → recent or hidden liability ⚠  
- Close to statement end → partial visibility ⚠  

These timing signals indicate increased credit risk.

---

## 📊 Final Output

The tool generates a clean, human-readable report showing:
- MCA Name  
- Deduction Pattern (Daily / Weekly / Monthly)  
- Average Deduction Amount  
- Advance Amount & Date  
- MCA Start Date  
- Risk Flags  

All results are displayed in a **professional Streamlit UI**.

---

## 🔐 Privacy-First Design

This tool is built with **data privacy as the top priority**:

- No third-party APIs  
- No cloud processing  
- No external data sharing  
- No data storage  

All analysis happens **locally on the user’s machine**.

---

## 🛠️ Technology Stack

- Python 3.9+
- Streamlit (UI)
- Pandas (data processing)
- Pure rule-based logic (explainable & auditable)

---

## 📁 Project Structure

