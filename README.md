# 🛡️ Microsoft Entra Privileged Identity Management (PIM) Lab  
### Just-In-Time Global Administrator | IAM Security Project

---

## 📌 Overview

This project demonstrates the implementation of Microsoft Entra Privileged Identity Management (PIM) to control privileged access using Just-In-Time (JIT) role activation.

Instead of permanent administrative access, roles are assigned as eligible, requiring MFA, justification, and time-bound activation.

This lab simulates how enterprises secure administrator privileges under a Zero Trust and Least Privilege model.

---

## 🏗️ Environment

- Microsoft Entra ID tenant  
- Microsoft Entra Privileged Identity Management  
- Break-glass administrator account  
- Standard user account  
- Azure Portal  

---

## 🛠️ Technologies

- Microsoft Entra ID  
- Privileged Identity Management (PIM)  
- Azure RBAC  
- Multi-Factor Authentication  
- Identity Governance  

---

## 🔐 Security Controls Implemented

- Eligible admin roles (no standing privileges)  
- MFA enforcement  
- Justification on activation  
- Time-bound elevation  
- Role auditing  
- Privileged role monitoring  

---

# ⚙️ Lab Build – Step-by-Step Implementation

---

## ✅ Step 1 — Verify Tenant & Accounts

Microsoft Entra admin center
→ Identity
→ Users
→ Confirm:
   - Break-glass admin account exists
   - Standard user account exists
✔ Emergency access account available
✔ Primary user not permanently privileged

## ✅ Step 2 — Open Privileged Identity Management
Azure Portal
→ Search "Privileged Identity Management"
→ Open PIM
→ Select "Microsoft Entra roles"
✔ Confirms PIM is enabled
✔ Opens privileged role management dashboard

## ✅ Step 3 — Configure Global Administrator Role Settings
text
Copy code
PIM
→ Microsoft Entra roles
→ Roles
→ Global Administrator
→ Role settings → Edit
Configured:

text
Copy code
Activation:
- Maximum activation time: 8 hours
- Require Azure MFA: Enabled
- Require justification: Enabled
- Require approval: Disabled (lab)

Assignment:
- Allow permanent eligible assignment: Enabled
✔ Enforces strong authentication
✔ Removes standing privilege risk

## ✅ Step 4 — Assign Eligible Global Administrator
text
Copy code
Global Administrator
→ Assignments
→ Add assignments
text
Copy code
Role: Global Administrator
Type: Eligible
Member: Felipe Restrepo
Scope: Directory
✔ User becomes eligible, not permanent admin
✔ No immediate privileged access

## ✅ Step 5 — Verify Eligible Assignment
text
Copy code
PIM
→ My roles
→ Microsoft Entra roles
→ Eligible assignments
Expected:

Role: Global Administrator
Status: Eligible
Action: Activate
✔ Confirms JIT configuration

## ✅ Step 6 — Activate Role (Just-In-Time Access)

My roles
→ Global Administrator
→ Activate
During activation:

- Enter justification
- Complete MFA challenge
- Select activation duration
- Submit
✔ Privileged access granted temporarily
✔ MFA and audit enforced

## ✅ Step 7 — Confirm Active Privileged Session

My roles
→ Active assignments
Expected:

Role: Global Administrator
State: Active
End time: [timestamp]
✔ Confirms successful elevation

## ✅ Step 8 — Validate Audit & Monitoring

PIM
→ Activity
→ Audit history
Verified:

- Role assignment events
- Activation requests
- Elevation timestamps
- Requestor identity
