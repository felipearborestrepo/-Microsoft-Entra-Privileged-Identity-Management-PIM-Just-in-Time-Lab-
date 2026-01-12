# 🔐 Microsoft Entra Privileged Identity Management (PIM) Lab  
## Global Administrator – Just-In-Time Access Implementation

![Banner](images/banner.png)

---

## 📌 Project Overview

This lab demonstrates how to implement **Microsoft Entra Privileged Identity Management (PIM)** to protect highly privileged roles using **Just-In-Time (JIT)** access.

The objective of this project was to remove standing Global Administrator access and replace it with a secure, auditable, time-bound elevation model.

---

## 🧠 Skills Demonstrated

- Microsoft Entra ID (Azure AD)  
- Privileged Identity Management (PIM)  
- Just-In-Time role activation  
- Azure MFA enforcement  
- Role-based access control (RBAC)  
- Privileged access auditing  
- Identity governance best practices  

---

## 🧰 Tools & Platform

- Microsoft Azure Portal  
- Microsoft Entra ID  
- Microsoft Entra Privileged Identity Management (P2)  

---

# 🛠️ Step-by-Step Implementation

---

## 1️⃣ Access Privileged Identity Management

Path:

Azure Portal → Microsoft Entra ID → Privileged Identity Management

Confirmed PIM availability and accessed Microsoft Entra roles.

📸 Screenshot: PIM Quick start  


---

## 2️⃣ Add Eligible Assignment (No Standing Privileges)

Path:

PIM → Microsoft Entra roles → Roles → Global Administrator → Assignments → Add assignments

Configuration:

- Role: Global Administrator  
- Member: Felipe Restrepo  
- Assignment type: Eligible  
- Permanently eligible: ✅  

This ensures the account has **no permanent admin power**.

📸 Screenshots:  

<img width="1365" height="303" alt="Screenshot 2026-01-12 084947" src="https://github.com/user-attachments/assets/17cd3f48-bfb8-4fb1-a61d-4207cf1628d8" />

<img width="1039" height="605" alt="Screenshot 2026-01-12 085039" src="https://github.com/user-attachments/assets/c42d26db-0f10-4708-abd3-d89c582cdd2e" />

<img width="618" height="604" alt="Screenshot 2026-01-12 085103" src="https://github.com/user-attachments/assets/724940fe-7abc-43a8-9de2-fec940d8108e" />

<img width="648" height="601" alt="Screenshot 2026-01-12 085217" src="https://github.com/user-attachments/assets/7206ce9a-a4a7-4b7e-9ff0-04dcd97695df" />

---

## 3️⃣ Verify Eligible Role Assignment

Path:

PIM → My roles → Eligible assignments

Confirmed Global Administrator role appears as **Eligible**.

📸 Screenshot:  

<img width="1361" height="603" alt="Screenshot 2026-01-12 085246" src="https://github.com/user-attachments/assets/75295d6d-1d2c-4ec3-a1b1-b2a19fb05f6f" />

---

## 4️⃣ Configure Global Administrator Role Settings

Path:

Global Administrator → Role settings → Edit

### 🔧 Activation Configuration

- ✅ Activation maximum duration: **1 hour**
- ✅ Require Azure MFA  
- ✅ Require justification  
- ❌ Ticket requirement disabled  
- ❌ Approval disabled (lab scope)

📸 Screenshot:  

<img width="118" height="122" alt="Screenshot 2026-01-12 085400" src="https://github.com/user-attachments/assets/c445537e-6123-4697-9280-e0e7b35c0fe6" />

<img width="490" height="574" alt="Screenshot 2026-01-12 085458" src="https://github.com/user-attachments/assets/c3d24c68-be4f-4044-9d28-06792c95c56a" />

<img width="556" height="247" alt="Screenshot 2026-01-12 085514" src="https://github.com/user-attachments/assets/b13b57fb-464a-42d7-8b7c-ae65c4e27fcb" />

<img width="645" height="610" alt="Screenshot 2026-01-12 085658" src="https://github.com/user-attachments/assets/ce0d8c3f-e5ab-440d-baf1-578b85a401fc" />

---

## 5️⃣ Configure Assignment Security Controls

Path:

Role settings → Assignment tab

yaml
Copy code

Settings applied:

- ✅ Allow permanent eligible assignment  
- ❌ Disable permanent active assignment  
- ✅ Require MFA on active assignment  
- ✅ Require justification  

📸 Screenshot:  
`/images/assignment-settings.png`

---

## 6️⃣ Activate Global Administrator Role (Felipe’s Account)

Path:

PIM → My roles → Activate

yaml
Copy code

Entered:

- Duration: 1 hour  
- Reason: `PIM Just-in-time project`

Azure MFA challenge completed.

📸 Screenshots:  
`/images/activate-role.png`  
`/images/activation-success.png`

---

## 7️⃣ Confirm Active Privileged Role

Path:

My roles → Active assignments

yaml
Copy code

Verified role status changed to **Activated** with expiration time.

📸 Screenshot:  
`/images/active-role.png`

---

## 8️⃣ Review Privileged Audit History

Path:

PIM → My audit history

yaml
Copy code

Confirmed logs for:

- Role assignment request  
- Role activation  
- Successful elevation  
- Approval and processing trail  

📸 Screenshot:  
`/images/audit-history.png`

---

# ✅ Final Results

- No standing Global Administrator privileges  
- Time-bound elevation (1 hour)  
- MFA-enforced activation  
- Justification required  
- Full audit visibility  
- Enterprise IAM best-practice applied  

---

# 🔍 Security Concepts Demonstrated

- Just-In-Time access  
- Least privilege  
- Privileged role governance  
- Zero Trust identity controls  
- Break-glass vs operational admin separation  
 
- Break-glass vs operational admin separation  
