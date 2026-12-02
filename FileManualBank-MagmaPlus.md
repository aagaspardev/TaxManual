# 📊 Magma Plus — Month-End Accounting Closing & Bank Reconciliation Manual

A practical, beginner-friendly **Month-End Accounting Closing and Bank Reconciliation Manual** built around a realistic corporate case study for the fictional company **Magma Plus**. 

Designed specifically for students, accounting interns, and professionals with zero prior background in bank reconciliation, this project translates technical bookkeeping rules into clear, visual, and actionable steps.

---

## 🎯 Project Objectives

Traditional accounting manuals often rely on dense academic jargon and monotonous layouts that overwhelm newcomers. This project was planned and structured around four core pillars:

1. **Zero-Jargon Pedagogy:** Explain every financial term, ledger entry, and bank code as if mentoring a complete beginner on their first day in an accounting department.
2. **Real-World Case Simulation:** Move beyond isolated theory by walking through a complete, end-to-end month-end closing scenario for **Magma Plus**.
3. **Analytical Methodology:** Teach a repeatable 4-step operational workflow to identify, classify, and resolve differences between bank statements and internal accounting records.
4. **High-Impact Visual Design:** Replace standard monochromatic templates with an editorial palette (**terracotta, burnt orange, and slate blue**), visual status badges, side-by-side comparative tables, and highlighted discrepancy rows to guide the reader's eye.

---

## 📘 Manual Architecture & Content Breakdown

The manual (`Manual de Conciliação Bancária e Fechamento - Exemplo de Empresa.pdf`) is organized into **five progressive sections** that mirror a real accounting closing routine:

### 1. The Inverted Logic (Bank Statement × General Ledger)
Before looking at numbers, the manual demystifies the #1 source of confusion for beginners: **why bank statements and accounting ledgers show opposite signs**.
* **Company Perspective (General Ledger / *Razão Contábil*):** The bank account is an **Asset** (*Ativo*). Money coming in is a **Debit (D)**; money going out is a **Credit (C)**.
* **Bank Perspective (Bank Statement / *Extrato Bancário*):** Your deposits represent a **Liability** (*Passivo*) for the bank (money it owes you). Therefore, inflows appear as **Credits (C)** and outflows appear as **Debits (D)**.

### 2. Original Financial Reports of Magma Plus
Presents the complete, unadjusted month-end documents for **Magma Plus** side by side:
* **Bank Statement (*Extrato Bancário*):** Shows all bank-cleared transactions, automatic direct debits, fees, yields, and the unadjusted bank ending balance.
* **Accounting General Ledger (*Razão Contábil*):** Shows all internally recorded receipts, supplier payments, issued checks, and the unadjusted book ending balance.
* **Visual Highlighting:** Unmatched rows are color-coded so readers can immediately spot where the two timelines diverge.

### 3. Operational 4-Step Reconciliation Workflow
A standardized checklist that can be applied to any company's month-end closing:
1. **Step 1 — Opening Balance Verification:** Confirm that the prior period's closing balance matches on both the bank statement and the general ledger.
2. **Step 2 — Tick-and-Tie (*Tique*):** Cross-check matching transactions (identical amounts and corresponding dates) on both reports and mark them as cleared.
3. **Step 3 — Isolation of Unmatched Items (*Sobras*):** Extract every remaining unticked line from the bank statement and every unticked line from the accounting ledger.
4. **Step 4 — Classification & Treatment:** Separate unmatched items into **Group A** (requires accounting journal adjustments) and **Group B** (timing differences that require no journal entries).

### 4. Root-Cause Diagnosis of the 5 Discrepancies
Walks the reader through each of the **5 discrepancies** identified in the Magma Plus closing, explaining *why* each happened and *how* to treat it:

| # | Discrepancy Item | Where It Appears | Classification | Action Required |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Electricity Bill (*Energia Elétrica* — Auto-Debit)** | Bank Statement only | **Group A** (Unrecorded Expense) | Record adjustment journal entry (Debit Expense / Credit Bank) |
| **2** | **Bank Maintenance Fee (*Tarifa Bancária*)** | Bank Statement only | **Group A** (Unrecorded Expense) | Record adjustment journal entry (Debit Bank Fees / Credit Bank) |
| **3** | **Automatic Sweep Yield (*Rendimento de Aplicação*)** | Bank Statement only | **Group A** (Unrecorded Revenue) | Record adjustment journal entry (Debit Bank / Credit Financial Income) |
| **4** | **Outstanding Check (*Cheque a Compensar*)** | General Ledger only | **Group B** (Timing Difference) | No journal entry; list on reconciliation schedule until cashed |
| **5** | **Deposit in Transit (*Depósito em Trânsito*)** | General Ledger only | **Group B** (Timing Difference) | No journal entry; list on reconciliation schedule until cleared |

### 5. Journal Entries, Proof of Reconciliation (*Prova Real*), & Closing Opinion
* **Accounting Journal Entries (*Lançamentos de Ajuste*):** Explicit Debit and Credit bookkeeping entries for the three Group A items so the General Ledger reflects true cash reality.
* **Reconciliation Proof Table (*Prova Real*):** Demonstrates mathematically how adjusting the Book Balance (for unrecorded bank items) and adjusting the Bank Balance (for
