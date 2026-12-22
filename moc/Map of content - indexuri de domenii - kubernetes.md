---
tags:
  - moc
  - kubernetes
status: learning
---

# Kubernetes — Map of Content

## Fundamente
- [[k8s-pod]] — unitatea de scheduling
- [[k8s-node]] — un worker în cluster
- [[k8s-service]] — abstractizare rețea peste Pod-uri
- [[k8s-ingress]] — routing HTTP/HTTPS la Services
- [[k8s-namespace]] — izolare logică

## Scheduling & Resurse
- [[k8s-limits-requests]] — CPU/memory per container
- [[k8s-hpa]] — auto-scaling pe CPU/RPS
- [[k8s-nodepool]] — autoscaling la nivel de node

## Configurare & Securi
- [[k8s-configmap]] — config non-secret
- [[k8s-secret]] — date sensibile (parole, TLS)
- [[k8s-rbac]] — permisiuni pe user/service account
- [[k8s-network-policy]] — restrictii de rețea între Pod-uri

## Observability
- [[k8s-probes]] — liveness / readiness / startup
- [[k8s-logging]] — sidecar vs. daemonset
- [[k8s-metrics]] — metrics-server, Prometheus

## GitOps & Deploy
- [[k8s-argocd]] — GitOps controller
- [[k8s-helm]] — templating + versioning
- [[k8s-canary]] — Istio / Argo Rollouts

## Proiecte mele
- [[2025-11-20-eks-homelab]] — cluster pe 3 noduri, ArgoCD + Terraform
- [[2025-12-05-istio-canary]] — canary deploy pe un serviciu

## Ce mai am de învățat
- [ ] Service Mesh (Istio) — am doar notițe, n-am făcut lab
- [ ] Kustomize vs. Helm — când folosești ce
- [ ] Multi-cluster federation
- [ ] eBPF (Cilium) — înlocuiește kube-proxy?

## Resurse
- [[resurse-k8s]] — cursuri, cărți, YouTube   


---
Un MOC nu e un fișier de conținut. E un **index + status + plan**.  Dacă scrii explicații acolo, le muti în notița de concept. MOC-ul rămâne scurt: titlu, link, o linie de contex