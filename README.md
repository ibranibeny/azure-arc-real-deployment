# Azure Arc workshop — real deployment (L400)

**Live guide:** https://ibranibeny.github.io/azure-arc-real-deployment/ (Bahasa Indonesia / English — switch with the ID/EN button or add `?lang=en`)

A step-by-step Azure Arc workshop built from a real lab deployment. Azure VMs in **Indonesia Central** play the on-premises datacenter (Windows Server 2025, Ubuntu 24.04, SQL Server 2022 Enterprise and a 3-node AKS cluster) and are managed through **Azure Arc in Southeast Asia**: Azure Monitor Agent with data collection rules, VM insights, SQL Server monitoring and best-practices assessment, Windows Server Management enabled by Azure Arc, machine configuration security baselines and Well-Architected Framework notes.

- Real screenshots from the lab, with the account, tenant and subscription details masked
- Animated architecture with six data flows, a guided tour and a WAF lens; animated onboarding sequence
- Timeline shown as elapsed time from the landing zone, not calendar dates

> Installing Azure Arc on Azure VMs is supported for evaluation and testing only — see Microsoft Learn: [Evaluate Azure Arc-enabled servers on an Azure virtual machine](https://learn.microsoft.com/en-us/azure/azure-arc/servers/plan-evaluate-on-azure-virtual-machine).

## What is in this repository

| Path | Content |
|---|---|
| `index.html` | Loads the guide |
| `guide/` | The single-page guide, split into parts for hosting |
| `img/` | Screenshots used by the guide |
| `diagram/` | Animated architecture diagram (Indonesian and English) — open in a browser |
