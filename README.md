<h1 align="center">Hey there 👋, I'm Sebastien</h1>
<h3 align="center">Site Reliability Engineer · Cloud Solutions Architect · AWS · Kubernetes (CKA)</h3>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ngems1&label=Profile%20views&color=0e75b6&style=flat" alt="profile views" />
</p>

<p align="center">
  <a href="mailto:ngemsebastien@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.credly.com/users/sebastien-ngembou"><img src="https://img.shields.io/badge/Credly-FF6B00?style=for-the-badge&logo=credly&logoColor=white" alt="Credly" /></a>
  <a href="https://github.com/ngems1/Sec-GitOps-platform"><img src="https://img.shields.io/badge/Featured_Project-181717?style=for-the-badge&logo=github&logoColor=white" alt="Featured project" /></a>
</p>

---

## 👨‍💻 About Me

- 🔭 I'm a **Cloud DevOps Engineer at Tech Consulting**, working across **AWS and Azure**.
- 📈 **Reliability first:** monitoring and alerting with Prometheus, Grafana, and CloudWatch, incident response, runbooks, canary rollbacks, and autoscaling, all aimed at uptime and fast recovery.
- 🏛️ **Architecture:** I design multi-account, multi-cloud AWS and GCP platforms (VPC, EKS, RDS, IAM) as Terraform code, built to be secure, scalable, and cost-aware. I hold AWS Solutions Architect and DevOps Professional certifications.
- 🛡️ **DevSecOps:** scanning, signing, and policy checks built into every release.
- 🌱 Currently building a **[Secure Multi-Cloud GitOps Platform](https://github.com/ngems1/Sec-GitOps-platform)** on AWS EKS and Google GKE.
- 💼 Open to **Site Reliability Engineer (SRE)** and **Cloud Solutions Architect** roles.
- 📫 Reach me at **ngemsebastien@gmail.com**

---

## 🏅 Certifications

- ☁️ AWS Certified DevOps Engineer – Professional
- ☁️ AWS Certified Solutions Architect – Associate
- ☁️ AWS Certified Developer – Associate
- ☸️ Certified Kubernetes Administrator (CKA)
- 🧱 HashiCorp Certified: Terraform Associate

👉 [Verify on Credly](https://www.credly.com/users/sebastien-ngembou)

---

## 🛠 Languages and Tools

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" alt="AWS" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg" alt="Azure" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/googlecloud/googlecloud-original.svg" alt="Google Cloud" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/terraform/terraform-original.svg" alt="Terraform" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/ansible/ansible-original.svg" alt="Ansible" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" alt="Docker" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kubernetes/kubernetes-original.svg" alt="Kubernetes" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/helm/helm-original.svg" alt="Helm" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/argocd/argocd-original.svg" alt="Argo CD" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/githubactions/githubactions-original.svg" alt="GitHub Actions" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/gitlab/gitlab-original.svg" alt="GitLab CI" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jenkins/jenkins-original.svg" alt="Jenkins" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/prometheus/prometheus-original.svg" alt="Prometheus" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/grafana/grafana-original.svg" alt="Grafana" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" alt="Linux" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" alt="Bash" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original-wordmark.svg" alt="Go" width="40" height="40"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" alt="Git" width="40" height="40"/>
</p>

**Security:** CodeQL · SonarQube · Checkov · Trivy · Kyverno · cosign

---

## 🚀 Featured Project

### [Secure Multi-Cloud GitOps Platform](https://github.com/ngems1/Sec-GitOps-platform)

- 🏛️ **Architecture:** AWS (VPC, EKS, RDS, IAM) and GKE provisioned with Terraform through GitHub Actions and OIDC, with no stored cloud keys.
- 🕸️ **Hub-and-spoke GitOps:** a central Argo CD hub cluster manages the spoke clusters (dev and prod on EKS, plus GKE) from a single Git source of truth, using ApplicationSets to roll out apps and policies to every spoke the same way.
- 🔁 **Delivery:** GitHub Actions + Argo CD deploy a 12-microservice app to Kubernetes, promoting the same tested image from dev to prod behind an approval gate.
- 🛡️ **Security:** CodeQL SAST, Checkov, image scanning, and signed images on every release.
- 📈 **Reliability (SRE):** Prometheus, Grafana, and canary rollbacks; failed Pods recovered in 5 seconds and autoscaling made the app ~10× faster under an 800-user stress test.

## 📂 More Projects

| Project | Focus |
|---|---|
| [k8s-pod-security-audit](https://github.com/ngems1/k8s-pod-security-audit) | Kubernetes security · Python |
| [secure-container-pipeline](https://github.com/ngems1/secure-container-pipeline) | Container supply-chain security · Go |
| [terraform-drift-detection](https://github.com/ngems1/terraform-drift-detection) | Terraform · drift detection · Python |
| [argocd-applicationset-multicluster](https://github.com/ngems1/argocd-applicationset-multicluster) | Argo CD · multi-cluster GitOps |
| [k8s-secret-sync-operator](https://github.com/ngems1/k8s-secret-sync-operator) | Kubernetes operator · secrets · Python |
| [terraform-k8s-monitoring-stack](https://github.com/ngems1/terraform-k8s-monitoring-stack) | Terraform · Kubernetes monitoring |
| [observability-sre](https://github.com/ngems1/observability-sre) | Observability · SRE practices · Python |
| [cross-account-cicd](https://github.com/ngems1/cross-account-cicd) | AWS cross-account CI/CD |
| [multi-az-vpc](https://github.com/ngems1/multi-az-vpc) | Terraform module for a multi-AZ VPC |

---

## 🔥 My Stats

<p align="center">
  <img src="https://streak-stats.demolab.com?user=ngems1&theme=dark&hide_border=true" alt="GitHub streak" />
</p>
