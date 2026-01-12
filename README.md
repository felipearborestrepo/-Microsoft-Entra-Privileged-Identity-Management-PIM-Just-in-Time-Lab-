# 🔐 Microsoft Entra Privileged Identity Management (PIM) Lab  
## Global Administrator – Just-In-Time Access Implementation

<img width="1536" height="1024" alt="c329f303-bedb-4297-8818-a8fcbe6bbeff" src="https://github.com/user-attachments/assets/beffb88e-4828-4158-ba9b-368621888388" />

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

<img width="1360" height="606" alt="image" src="https://github.com/user-attachments/assets/d0f5963e-43b8-429e-8d21-168c128081eb" />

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

Settings applied:

- ✅ Allow permanent eligible assignment  
- ❌ Disable permanent active assignment  
- ✅ Require MFA on active assignment  
- ✅ Require justification  

📸 Screenshot:  

<img width="563" height="603" alt="Screenshot 2026-01-12 085742" src="https://github.com/user-attachments/assets/ddf86c27-c03d-402a-a16b-7ce34acb9e71" />

<img width="1362" height="603" alt="Screenshot 2026-01-12 090440" src="https://github.com/user-attachments/assets/abf11731-aeb8-4b9d-a257-2f9864f29d32" />

---

## 6️⃣ Activate Global Administrator Role (Felipe’s Account)

<img width="219" height="51" alt="Screenshot 2026-01-12 090520" src="https://github.com/user-attachments/assets/13d5a253-debe-4cf7-8d8f-c35017109533" />

Path:

PIM → My roles → Activate

Entered:

- Duration: 1 hour  
- Reason: `PIM Just-in-time project`

Azure MFA challenge completed.

📸 Screenshots:  

<img width="1276" height="344" alt="Screenshot 2026-01-12 090538" src="https://github.com/user-attachments/assets/d2a17c8a-f9f1-47e0-83b1-37bdbe33c3f6" />

<img width="588" height="552" alt="Screenshot 2026-01-12 090638" src="https://github.com/user-attachments/assets/d2e1706b-4666-4894-b065-4ef58808e2e2" />

<img width="597" height="562" alt="Screenshot 2026-01-12 091012" src="https://github.com/user-attachments/assets/19262ab5-c57a-4375-b353-c4d0c3381a6f" />

---

## 7️⃣ Confirm Active Privileged Role

Path:

My roles → Active assignments

Verified role status changed to **Activated** with expiration time.

📸 Screenshot:  

<img width="1359" height="365" alt="Screenshot 2026-01-12 091128" src="https://github.com/user-attachments/assets/b44c7d60-f432-4b9f-a1ab-385f587015b0" />

---

## 8️⃣ Review Privileged Audit History

Path:

PIM → My audit history

Confirmed logs for:

- Role assignment request  
- Role activation  
- Successful elevation  
- Approval and processing trail  

📸 Screenshot:  

<img width="1356" height="375" alt="Screenshot 2026-01-12 091223" src="https://github.com/user-attachments/assets/7b5565b6-72ac-40d6-99df-277de153237e" />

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
