
Save Page. ✅  

---

### 4️⃣ CI/CD Pipeline Page Banao  
Title: `CI-CD-Pipeline`  
Content paste karo:  

```md
# 🔄 CI/CD Pipeline

This repository uses **GitHub Actions** for automated Terraform workflows.

**Pipeline Stages:**
1. **Terraform Init & Plan** – Runs on workflow_dispatch or PR
2. **Manual Approval (Prod only)** – Protects production environment
3. **Terraform Apply** – Deploys infrastructure
4. **Terraform Destroy** – Optional cleanup job
