# 🏗 Architecture Overview

This Landing Zone is built using **Hub-and-Spoke Architecture**:

- **Hub VNet** – Central network containing Azure Firewall, Bastion, and shared services
- **Spoke VNets** – Separate VNets for Dev, Staging, and Prod workloads
- **VNet Peering** – Secure communication between Hub and Spoke networks
- **Key Vault** – Centralized secret management
- **Network Security Groups (NSG)** – Control inbound/outbound traffic
- **Log Analytics + Azure Monitor** – Centralized logging and monitoring

---

### 🎯 Benefits
- **Security** – Centralized firewall & RBAC
- **Scalability** – Add new spokes easily
- **Governance** – Enforced through Azure Policy
- **Cost Management** – Budgets and alerts enabled
