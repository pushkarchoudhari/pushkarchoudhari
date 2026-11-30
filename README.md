<h1 align="center">Pushkar Choudhari</h1>

<p align="center">
  <b>DevOps / Site Reliability Engineer @ LTIMindtree · Bengaluru, India</b><br/>
  Kubernetes · Terraform · Azure · Prometheus · CI/CD · AZ-400 · AZ-104
</p>

<p align="center">
  <a href="https://pushkarchoudhari.com"><img src="https://img.shields.io/badge/Portfolio-pushkarchoudhari.com-0077B6?style=for-the-badge&logo=google-chrome&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/pushkarchoudhari/"><img src="https://img.shields.io/badge/LinkedIn-pushkarchoudhari-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:cpushkar9601@gmail.com"><img src="https://img.shields.io/badge/Email-cpushkar9601@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

### What I do

At **LTIMindtree** I run production Kubernetes (AKS) for client application teams:
Terraform infrastructure, GitOps delivery with ArgoCD, CI/CD in Azure DevOps and GitHub Actions,
Prometheus/Grafana monitoring, and incident response with root cause analysis and postmortems.

Outside work I build reliability tooling, mostly around **SLOs**: burn-rate alerting, load-test
release gates, and test clusters that CI creates and throws away on every push.

### Featured projects

| Project | What it shows |
| --- | --- |
| [**sentinel-sre-platform**](https://github.com/pushkarchoudhari/sentinel-sre-platform) | Kubernetes platform for a payment API. Prometheus SLO burn-rate alerts unit-tested with promtool, Grafana dashboards as code, runbooks. CI spins up a 3-node kind cluster per push and blocks releases that breach SLOs under k6 load or carry HIGH/CRITICAL CVEs. *In progress: remediation agent; AWS EKS, Azure AKS and Oracle Cloud with Terraform.* |
| [**end-to-end-cicd-pipeline**](https://github.com/pushkarchoudhari/end-to-end-cicd-pipeline) | GitHub Actions pipeline: Semgrep, npm audit and Trivy gates, Cosign-signed images on GHCR, Helm deploy with atomic rollback to an ephemeral kind cluster plus smoke tests. ArgoCD dev/staging/prod promotion designed behind a flag. |
| [**azure-vm-automation**](https://github.com/pushkarchoudhari/azure-vm-automation) | Modular Terraform (network, security, compute) for an Azure VM stack. CI runs fmt, validate, tflint and a Trivy IaC scan on every push; plan/apply are manual and approval-gated. |
| [**ai-security-api**](https://github.com/pushkarchoudhari/ai-security-api) | FastAPI service in front of an LLM with RBAC, rate limiting and audit logging |

### Tools I use

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

### Certifications

AZ-400 Microsoft Certified: DevOps Engineer Expert · AZ-104 Microsoft Certified: Azure Administrator Associate ·
Claude Certified Developer – Foundations

### Education

B.Tech, Instrumentation Engineering · Vishwakarma Institute of Technology, Pune · 2019–2023
