<div align="center">

<img src="./assets/header.svg" alt="Mohamed Sabry — DevOps & Platform Engineer" width="100%"/>

<a href="https://www.linkedin.com/in/mohamed-sabry-5a857822a/"><img src="https://img.shields.io/badge/LinkedIn-Mohamed%20Sabry-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://sabrywoork-lab.github.io"><img src="https://img.shields.io/badge/Portfolio-sabrywoork--lab.github.io-0f766e?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
<a href="mailto:sabry.woork@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<img src="https://img.shields.io/badge/Based%20in-Cairo%2C%20Egypt-334155?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Cairo, Egypt"/>

<img src="./assets/divider.svg" width="100%"/>

</div>

## 👋 About me

<img align="right" src="./assets/terminal.svg" width="52%" alt="whoami terminal"/>

I'm a **DevOps & Platform Engineer** at **Al Ahly Momkn**, a fintech e-payments company in Cairo. I run **production Kubernetes in a fully on-premises, air-gapped, PCI-DSS environment**, where there's no cloud and no managed services, so everything has to be built and kept running in-house.

- 🧭 **Path:** Senior DevOps → **Platform Engineer** → DevOps Architect
- 🏗️ **Focus:** internal platforms, GitOps, observability, and developer self-service
- 🔐 **Comfort zone:** regulated environments, audits, SSO, and least-privilege RBAC
- 🗣️ **Languages:** Arabic (native) · English (professional)
- 📚 **Background:** B.Sc. Computers & Information Sciences, Mansoura University · ITI Data Engineering track

<br clear="right"/>

<img src="./assets/divider.svg" width="100%"/>

## 🚀 Highlights

| | What I built | Impact |
|---|---|---|
| 📡 | **Hub-and-spoke observability platform** built on OpenTelemetry (gateway + collectors + agents) across multiple RKE2 clusters, feeding Prometheus and Grafana | Metrics payload **19 MB → 3.9 MB** (−80%), active series **~20k → ~5.7k**, scrape spikes **90 s → ~1 s**, no failed scrapes |
| 🔁 | **GitOps delivery** with ArgoCD (app-of-apps, ApplicationSets, RBAC) and Helm across the dev → test → UAT → staging → prod path | Repeatable, auditable deployments for multi-environment fintech services |
| 🔐 | **SSO & identity** with Keycloak (OIDC) for platform tools, plus a Kerberos/LDAP database auth migration for services on Kubernetes | Centralised login for audit compliance and moved services to directory-based DB auth |
| ☸️ | **Cluster operations** for RKE2 and kubeadm (node joins, apiserver/etcd recovery, CSI storage, CoreDNS, HAProxy control-plane LB) | Production incidents resolved, with SOPs and structured post-incident reports |
| 🛠️ | **CI/CD hardening** for GitLab runners, Jenkins pipelines, and Nexus registries for air-gapped image supply | Recovered build servers and added automated cleanup to prevent repeats |

<img src="./assets/pipeline.svg" width="100%" alt="Commit → Build → Test → Scan → Deploy → Observe"/>

## 🧰 Tech stack

**Platforms & orchestration**
<br/>
<img src="https://skillicons.dev/icons?i=kubernetes,docker,linux,redhat,ubuntu,nginx&perline=12" alt="Platforms"/>

**CI/CD & GitOps**
<br/>
<img src="https://skillicons.dev/icons?i=gitlab,jenkins,git,github&perline=12" alt="CI/CD"/>

**Observability & data**
<br/>
<img src="https://skillicons.dev/icons?i=prometheus,grafana,elasticsearch,rabbitmq,redis&perline=12" alt="Observability"/>

**Scripting & tooling**
<br/>
<img src="https://skillicons.dev/icons?i=bash,python,vim,vscode&perline=12" alt="Scripting"/>

<p>
<img src="https://img.shields.io/badge/RKE2-0075A8?style=flat-square&logo=rancher&logoColor=white"/>
<img src="https://img.shields.io/badge/Rancher-0075A8?style=flat-square&logo=rancher&logoColor=white"/>
<img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white"/>
<img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white"/>
<img src="https://img.shields.io/badge/Istio-466BB0?style=flat-square&logo=istio&logoColor=white"/>
<img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white"/>
<img src="https://img.shields.io/badge/Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black"/>
<img src="https://img.shields.io/badge/Nexus-1B1C30?style=flat-square&logo=sonatype&logoColor=white"/>
<img src="https://img.shields.io/badge/Kong-003459?style=flat-square&logo=kong&logoColor=white"/>
<img src="https://img.shields.io/badge/HAProxy-106DA9?style=flat-square&logoColor=white"/>
<img src="https://img.shields.io/badge/PCI--DSS-0f766e?style=flat-square"/>
</p>

<img src="./assets/divider.svg" width="100%"/>

## 🛰️ Currently

```yaml
working_on:
  - Rolling out the observability platform to every cluster (spoke onboarding)
  - Traces via OpenTelemetry + Istio service mesh
  - Platform-engineering patterns: golden paths & self-service for dev teams
learning_2027:   # on-prem foundations first, cloud after
  - RHCSA
  - CKA — Certified Kubernetes Administrator
  - GitLab CI/CD in depth
  - Observability depth
  - Cloud
open_to:
  - Platform / DevOps engineering roles (remote-friendly)
  - Technical writing & teaching DevOps in Arabic and English
```

## 📌 Featured project

**[EGP Budget Planner](https://sabrywoork-lab.github.io/egp-budget-planner/)**: a local-first, installable PWA for salary-cycle budgeting in Egyptian pounds. Arabic/English with RTL, dark/light mode, works offline, and keeps all data in the browser's IndexedDB with no backend. Built with React, TypeScript, Vite, Dexie and Recharts, and covered by 59 unit tests for the money logic.

<div align="center">

<img src="./assets/divider.svg" width="100%"/>

<sub>Built with pixels and YAML · <i>"If it isn't observable, it isn't production."</i></sub>

</div>
