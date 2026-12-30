<p align="center">
  <img src="assets/terminal-intro.svg" alt="Linux terminal intro: Gowshick Subramanian, Senior Platform Engineer, OpenShift, Kubernetes, Linux, AWS, CI/CD, GitOps, hybrid cloud, AI/ML and GPU infrastructure" width="860">
</p>

# Hi, I'm Gowshick Subramanian

### Senior Platform Engineer

**OpenShift · Kubernetes · Linux · AWS · CI/CD · GitOps · Hybrid Cloud · AI/ML & GPU Infra**

![CKA](https://img.shields.io/badge/Certified-CKA-C92A2A)
![AWS Certified](https://img.shields.io/badge/AWS_Certified-Solutions_Architect_Associate-C92A2A)
![OpenShift](https://img.shields.io/badge/OpenShift-4.x-C92A2A)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS_%7C_AKS-303A4A)
![AWS](https://img.shields.io/badge/AWS-ROSA-303A4A)
![Linux](https://img.shields.io/badge/Linux-Administration-303A4A)
![CI/CD](https://img.shields.io/badge/CI%2FCD-Pipelines-303A4A)
![GitOps](https://img.shields.io/badge/GitOps-Deployments-303A4A)
![Hybrid Cloud](https://img.shields.io/badge/Hybrid_Cloud-AWS_%2B_Azure_Arc-303A4A)
![AI](https://img.shields.io/badge/AI%2FML-GPU_infra-303A4A)

I look after Red Hat OpenShift 4.x clusters in production across hybrid cloud. When something breaks, I trace it to the root cause and fix it, and between incidents I handle upgrades and routine maintenance. My 7 years in the field also cover Linux administration and AWS DevOps, working with EKS, CI/CD pipelines, infrastructure as code and GitOps deployments. I'm a Certified Kubernetes Administrator (CKA) and an AWS Certified Solutions Architect – Associate.

---

## What I do

- **Administer OpenShift:** handle cluster maintenance, version upgrades and troubleshooting for OCP 4.x across multiple environments.
- **Run OpenShift and Kubernetes on AWS:** manage ROSA and EKS clusters, and deploy applications with Helm.
- **Deploy with GitOps:** use existing GitOps workflows and CI/CD pipelines to deploy applications and changes.
- **Keep production healthy:** troubleshoot critical incidents and protect availability.
- **Support AI/ML:** deploy and manage AI/ML workloads.

---

## Tech stack

| Area | Tools |
|---|---|
| **Platforms** | Red Hat OpenShift (OCP 4.x), ROSA, Kubernetes, EKS, AKS |
| **Cloud** | AWS, Azure Arc, hybrid cloud |
| **Delivery** | Helm, CI/CD, GitOps, infrastructure as code |
| **Operations** | OpenShift administration, Linux administration, observability, production support |
| **AI** | AI/ML workloads, GPU and AI infrastructure, GitHub Copilot |

**Certifications:**

- Certified Kubernetes Administrator (CKA)
- AWS Certified Solutions Architect – Associate

---

## Featured work

| Repo | What you'll find |
|---|---|
| [**cka-exam-preparation-notes**](https://github.com/gowshick-subramanian-infra/cka-exam-preparation-notes) | CKA notes and practice, folder by folder: YAML, broken apps to fix, and ten timed tasks with a checking script |
| [**openshift-banking-reference-platform**](https://github.com/gowshick-subramanian-infra/openshift-banking-reference-platform) | Reference implementation of a production-style OpenShift platform for a fictional banking environment |

---

## How I troubleshoot

**Restore service first, then find the root cause. Trust evidence over guesses.**

| Step | What I ask or do | Command or action |
|---|---|---|
| **1.&nbsp;Impact** | Who is affected, and since when? Is it one pod, one node or the whole cluster? | `kubectl get pods -A -o wide`<br>`kubectl get nodes` |
| **2.&nbsp;Changes** | What was deployed, upgraded or edited just before? | `kubectl rollout history deploy/<name>`<br>`oc get clusterversion` |
| **3.&nbsp;Restore** | Can I roll back safely while I investigate? | Revert in Git, or<br>`kubectl rollout undo deploy/<name>` |
| **4.&nbsp;Analyse** | **Describe:** state, exit code, probes and limits<br>**Events:** scheduling, image and volume errors<br>**Logs:** the last lines before the crash<br>**Metrics:** CPU and memory | `kubectl describe pod <pod>`<br>`kubectl events --for pod/<pod>`<br>`kubectl logs <pod> --previous`<br>`kubectl top pod <pod>` |
| **5.&nbsp;Fix** | Change one thing at a time, with a way to undo it. | `kubectl diff -f <file>` |
| **6.&nbsp;Verify** | Test it the way a user would. | `kubectl rollout status deploy/<name>`<br>`curl -I https://<app-url>` |
| **7.&nbsp;Prevent** | How do we stop it happening again? | Write it down and add an alert |

<p align="center">
  <img src="assets/follow-the-request.png" alt="Follow the request: check the Route or Ingress, Service, Pod, Container, Node and Platform in turn, and stop at the first wrong answer" width="860">
</p>

---

## Connect

**LinkedIn:** [www.linkedin.com/in/gowshick-subramanian-openshift-aws](https://www.linkedin.com/in/gowshick-subramanian-openshift-aws)
