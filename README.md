# Procure-to-Pay (P2P) Process in SAP Materials Management (MM)

## 📌 Overview

This repository presents a comprehensive capstone project on the **Procure-to-Pay (P2P)** process implemented using **SAP Materials Management (MM)** with integration into **SAP Financial Accounting (FI)**.

The project is based on a realistic business scenario of **ABC Manufacturing Pvt. Ltd.**, demonstrating how an organization manages its end-to-end procurement lifecycle — from vendor creation to final payment processing — using SAP.

---

## 🎯 Objective

The objective of this project is to:

* Understand the complete Procure-to-Pay lifecycle
* Analyze SAP MM’s role in procurement and inventory management
* Study integration between SAP MM and SAP FI
* Demonstrate how SAP automates and controls procurement processes

---

## 🏢 Business Scenario

**Company:** ABC Manufacturing Pvt. Ltd.
**Industry:** Manufacturing
**Use Case:** Procurement of raw materials (e.g., cold-rolled steel sheets) from vendors

The project simulates real-world procurement challenges and demonstrates how SAP MM resolves them through structured workflows and automation.

---

## 🔄 End-to-End P2P Process Flow

```
Vendor → Purchase Requisition → Purchase Order → Goods Receipt → Invoice Verification → Payment
```

---

## ⚙️ Process Breakdown

### 1. Vendor Master Creation (XK01)

Creation of centralized vendor records including financial and purchasing data.

### 2. Purchase Requisition (ME51N)

Internal request raised by departments to procure materials.

### 3. RFQ & Vendor Evaluation (ME41 / ME49)

Quotation process to select the most suitable vendor.

### 4. Purchase Order (ME21N)

Formal procurement document issued to the vendor.

### 5. Goods Receipt (MIGO)

Recording of material receipt and automatic inventory update.

### 6. Invoice Verification (MIRO)

Validation using **Three-Way Matching**:

* Purchase Order
* Goods Receipt
* Vendor Invoice

### 7. Payment Processing (F110)

Automated payment execution via SAP FI Accounts Payable.

---

## 🔗 SAP MM – FI Integration

The P2P cycle ensures real-time integration between procurement and financial accounting:

* Goods Receipt → Updates inventory and posts accounting entries
* Invoice Verification → Creates vendor liability
* Payment Run → Clears vendor account

The **GR/IR (Goods Receipt / Invoice Receipt)** clearing account acts as the bridge between MM and FI modules.

---

## 🧠 Key Concepts Covered

* Three-Way Matching (PO–GR–Invoice)
* Release Strategy (Approval Workflow)
* GR/IR Clearing Mechanism
* Automatic Payment Program (F110)
* Vendor Master Data Management

---

## 🛠️ Technology Stack

* **ERP Platform:** SAP S/4HANA
* **Module:** SAP Materials Management (MM)
* **Integration:** SAP Financial Accounting (FI)
* **Tools Used:** Microsoft Word, PowerPoint
* **Version Control:** GitHub

---

## ✨ Key Features

* End-to-end procurement automation
* Real-time inventory and financial tracking
* Automated invoice validation
* Structured approval workflows
* Audit-ready transaction tracking

---

## 📊 Business Benefits

* Reduced procurement cycle time
* Elimination of duplicate payments
* Improved vendor management
* Increased financial transparency
* Enhanced operational efficiency

---

## ⚠️ Limitations

* High initial implementation cost
* Requires skilled SAP consultants
* User training and change management needed

---

## 🚀 Future Enhancements

* Integration with SAP Ariba (supplier network)
* AI-driven demand forecasting
* Vendor self-service portal
* Blockchain-based delivery verification
* Mobile-based SAP Fiori applications

---

## 📄 Documentation

The complete project report is available in this repository:

📎 **SAP_MM_P2P_Project_Report.pdf**

---

## 👤 Author

**Aditya Keshav**
Roll Number: 2306176

---

## 📢 Disclaimer

This project is created for academic purposes only. All company names, vendor details, and financial data used are fictitious and intended solely for demonstration.

---

## ⭐ Conclusion

The Procure-to-Pay (P2P) process in SAP MM demonstrates how organizations can achieve seamless integration between procurement and finance. By automating workflows and enforcing validation mechanisms such as three-way matching, SAP ensures accuracy, transparency, and efficiency in enterprise procurement operations.
