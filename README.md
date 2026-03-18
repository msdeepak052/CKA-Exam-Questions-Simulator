# CKA Exam Simulator — Killercoda Edition

**100 hands-on questions** | **5 batches × 20 questions each** | Real Kubernetes cluster

---

## Quick Start (on Killercoda)

```bash
chmod +x run.sh batch*.sh
./run.sh
```

> Run on the **controlplane node** of a Killercoda Kubernetes playground.
> Verify node names first: `kubectl get nodes`

---

## All 100 Questions

### Batch 1 — Pods & Deployments (Q1–Q20)
| Q | Topic |
|---|-------|
| 1 | Create pod with labels (app=web, tier=frontend) |
| 2 | Fix deployment with wrong image (ImagePullBackOff) |
| 3 | Scale deployment to 4 replicas |
| 4 | Rolling update deployment image (nginx:1.23 → 1.25) |
| 5 | Pod with resource requests & limits |
| 6 | Create a DaemonSet |
| 7 | Create a Job |
| 8 | Create a CronJob (every minute) |
| 9 | Fix CrashLoopBackOff pod (bad command) |
| 10 | Multi-container pod (sidecar pattern) |
| 11 | Pod with init container |
| 12 | Pod with httpGet liveness probe |
| 13 | Pod with httpGet readiness probe |
| 14 | Add annotation to deployment |
| 15 | Pod with nodeSelector (label node first) |
| 16 | Rollback a deployment to previous revision |
| 17 | Create a static pod |
| 18 | Pod with literal environment variables |
| 19 | Pod using a ServiceAccount |
| 20 | Change deployment update strategy to Recreate |

### Batch 2 — Services & Networking (Q21–Q40)
| Q | Topic |
|---|-------|
| 21 | Create a ClusterIP service |
| 22 | Fix service with wrong pod selector |
| 23 | Create NodePort service on port 30090 |
| 24 | NetworkPolicy: allow role=api → role=db on port 5432 |
| 25 | NetworkPolicy: deny all ingress to namespace |
| 26 | Create a headless service (clusterIP: None) |
| 27 | Fix service with wrong targetPort |
| 28 | NetworkPolicy: allow ingress from labeled namespace |
| 29 | Create multi-port service (80 & 443) |
| 30 | Expose deployment as ClusterIP |
| 31 | Service with sessionAffinity=ClientIP |
| 32 | NetworkPolicy: deny all egress |
| 33 | Create ExternalName service |
| 34 | NetworkPolicy: allow from specific pod + port |
| 35 | Fix service with wrong port number |
| 36 | NodePort service on port 30095 |
| 37 | NetworkPolicy: allow egress to port 443 only |
| 38 | NetworkPolicy: allow ingress from CIDR 10.0.0.0/8 |
| 39 | Service with named port |
| 40 | Fix service with wrong selector AND port |

### Batch 3 — ConfigMaps, Secrets & Storage (Q41–Q60)
| Q | Topic |
|---|-------|
| 41 | Create ConfigMap from literals (3 keys) |
| 42 | Create ConfigMap from env file |
| 43 | Mount ConfigMap as volume at /etc/config |
| 44 | Inject all ConfigMap keys via envFrom |
| 45 | Inject specific ConfigMap keys as env vars |
| 46 | Create generic Secret |
| 47 | Mount Secret as volume at /etc/tls |
| 48 | Secret keys as individual env vars (secretKeyRef) |
| 49 | Fix pod: wrong ConfigMap key reference |
| 50 | Fix pod: wrong Secret name reference |
| 51 | Create PersistentVolume (hostPath, 1Gi) |
| 52 | Create PVC that binds to existing PV |
| 53 | Fix PVC stuck in Pending (wrong StorageClass) |
| 54 | Pod mounting a PVC at /data |
| 55 | Deployment with PVC mount at /app/data |
| 56 | Pod with emptyDir shared between 2 containers |
| 57 | Pod with hostPath volume (/var/log) |
| 58 | ConfigMap as env var AND volume in same pod |
| 59 | Create docker-registry secret + imagePullSecret |
| 60 | End-to-end: Create PV + PVC + Pod |

### Batch 4 — RBAC, Security & Scheduling (Q61–Q80)
| Q | Topic |
|---|-------|
| 61 | Create a ServiceAccount |
| 62 | Create Role + RoleBinding |
| 63 | Create ClusterRole + ClusterRoleBinding |
| 64 | Fix RBAC: create missing RoleBinding |
| 65 | Pod with runAsUser + runAsGroup securityContext |
| 66 | Pod with readOnlyRootFilesystem |
| 67 | Pod with added capability NET_ADMIN |
| 68 | Create ResourceQuota for namespace |
| 69 | Create LimitRange for namespace |
| 70 | Taint node + create pod with toleration |
| 71 | NodeAffinity: required scheduling (label node first) |
| 72 | NodeAffinity: preferred scheduling |
| 73 | Pod anti-affinity (spread across nodes) |
| 74 | Schedule pod on specific node via nodeName |
| 75 | Cordon a node + add maintenance label |
| 76 | Create PodDisruptionBudget (minAvailable=2) |
| 77 | RBAC for deployment management (apps apiGroup) |
| 78 | Pod with runAsGroup + fsGroup |
| 79 | Create namespace + apply ResourceQuota |
| 80 | ClusterRole for non-resource URL (/healthz) |

### Batch 5 — Troubleshooting & Cluster Management (Q81–Q100)
| Q | Topic |
|---|-------|
| 81 | Fix deployment: ImagePullBackOff |
| 82 | Fix pod: CrashLoopBackOff (bad command) |
| 83 | Fix service: no endpoints (wrong selector) |
| 84 | Fix deployment: failing readiness probe path |
| 85 | Fix pod: stuck in Pending (wrong nodeSelector) |
| 86 | Fix pod: wrong ConfigMap name reference |
| 87 | Fix pod: wrong Secret key reference |
| 88 | Fix missing RBAC: create ClusterRoleBinding |
| 89 | Cordon + drain + uncordon a node |
| 90 | Fix deployment: wrong containerPort |
| 91 | Find all not-running pods and save to file |
| 92 | Fix pod: wrong PVC claim name |
| 93 | Fix deployment: update old image tag |
| 94 | Label node + create pod with nodeSelector |
| 95 | Scale deployment down from 6→2 + verify |
| 96 | Fix service: wrong protocol (UDP → TCP) |
| 97 | Create namespace + LimitRange + verify auto-limits |
| 98 | Fix deployment: wrong command flag |
| 99 | Multi-container pod: save logs to file |
| 100 | Cluster health check: nodes + system pods |

---

## Controls

| Key | Action |
|-----|--------|
| `Enter` | Validate your answer |
| `h` | Show hint |
| `r` | Reset the question environment |
| `s` | Skip question |
| `a` | Run all 20 questions in batch |
| `b` | Back to batch menu |
| `s` (batch menu) | View session score |
| `q` | Quit |

---

## File Structure

```
exam-questions/
├── run.sh       ← Main launcher
├── batch1.sh    ← Q1–Q20:  Pods & Deployments
├── batch2.sh    ← Q21–Q40: Services & Networking
├── batch3.sh    ← Q41–Q60: ConfigMaps, Secrets & Storage
├── batch4.sh    ← Q61–Q80: RBAC, Security & Scheduling
├── batch5.sh    ← Q81–Q100: Troubleshooting & Cluster Mgmt
└── README.md
```
