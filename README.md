# Hi, I'm Wassim Ghiloufi 👋

**Cloud / DevOps Engineer** based in Tunis, Tunisia — I build and operate production Kubernetes platforms with a focus on GitOps, automation, and observability.

- 🔧 Currently: Cloud/DevOps Engineer at **Unfrauded** — running production Kubernetes, ArgoCD-based GitOps, and multi-cloud infrastructure (AWS, Azure, GCP)
- 🎓 Engineering degree in IT Architecture & Cloud Computing (ESPRIT) · AWS Certified Cloud Practitioner
- 🌱 Interests: platform engineering, SRE practices, DevSecOps
- 📫 Reach me: [LinkedIn](https://www.linkedin.com/in/ghiloufi-w/) · ghiloufiwassim@gmail.com

## 🛠️ Stack

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?logo=googlecloud&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Vault](https://img.shields.io/badge/Vault-FFEC6E?logo=vault&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)

## 📂 Featured projects

| Project | What it shows |
|---|---|
| [k8s-gitops-platform](https://github.com/Ghiloufi1998/k8s-gitops-platform) | Full GitOps platform on Kubernetes: Kind + ArgoCD app-of-apps + Helm + Prometheus/Grafana — runnable on a laptop |
| [devsecops-pipeline-demo](https://github.com/Ghiloufi1998/devsecops-pipeline-demo) | Node.js API with a complete DevSecOps pipeline: lint, tests, Docker build, Trivy scanning, GHCR publish |
| [terraform-aws-infra](https://github.com/Ghiloufi1998/terraform-aws-infra) | Reusable Terraform modules (VPC, S3+CloudFront static site) with CI validation on every PR |

The pipeline and platform repos are wired together: the CI-built, Trivy-scanned image is published to [GHCR](https://github.com/Ghiloufi1998/devsecops-pipeline-demo/pkgs/container/devsecops-pipeline-demo) and deployed by ArgoCD in the GitOps platform.

> ⚡ These repos are small by design: each one demonstrates a production practice end-to-end and can be cloned and run locally.
