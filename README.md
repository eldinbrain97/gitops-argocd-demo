# gitops-argocd-demo

A **GitOps** reference repo showing declarative continuous delivery with
**Argo CD** using the **app-of-apps** pattern — with automated sync, self-heal,
and **multi-environment promotion** across `dev` → `staging` → `prod`.

Git is the single source of truth: you change a manifest, commit, and Argo CD
reconciles the cluster to match. No `kubectl apply` by hand, no drift.

> ⚠️ Sanitized, generic reference implementation — no proprietary config.

---

## 🧭 How it works (app-of-apps)

```
            ┌──────────────────────────────────────────────┐
            │                 Git repo (this)              │
            │                                              │
            │   bootstrap/root-app.yaml  (the "root" App)  │
            │              │                               │
            │              ▼ points at                     │
            │   apps/  ── dev-app.yaml                     │
            │          ── staging-app.yaml                 │
            │          ── prod-app.yaml                    │
            │              │                               │
            │              ▼ each points at                │
            │   manifests/<env>/  (the actual K8s YAML)    │
            └──────────────────────────────────────────────┘
                           │  Argo CD watches & syncs
                           ▼
            ┌──────────────────────────────────────────────┐
            │   Kubernetes cluster (dev / staging / prod)  │
            └──────────────────────────────────────────────┘
```

- **Root Application** (`bootstrap/root-app.yaml`) manages the per-env child
  Applications — apply it once and Argo CD bootstraps everything else.
- Each **child Application** (`apps/*.yaml`) tracks a path under `manifests/`.
- **Promotion** = open a PR that bumps the image tag in the next env's manifest.
  Merge → Argo CD rolls it out. Fully auditable in Git history.

---

## 📁 Structure

```
.
├── bootstrap/
│   └── root-app.yaml          # app-of-apps root (apply once)
├── apps/
│   ├── dev-app.yaml           # Argo CD Application → manifests/dev
│   ├── staging-app.yaml       # → manifests/staging
│   └── prod-app.yaml          # → manifests/prod (manual sync / approvals)
└── manifests/
    ├── base/                  # shared Deployment + Service (Kustomize base)
    ├── dev/                   # dev overlay (replicas, image tag)
    ├── staging/               # staging overlay
    └── prod/                  # prod overlay
```

Manifests use **Kustomize** so each environment is a thin overlay on a shared base.

---

## 🚀 Usage

> Prereqs: a Kubernetes cluster + Argo CD installed.

```bash
# 1. Bootstrap everything with the root app-of-apps
kubectl apply -f bootstrap/root-app.yaml -n argocd

# 2. Watch Argo CD create the per-env apps and sync them
kubectl get applications -n argocd

# 3. Promote a release: bump the image tag in manifests/staging,
#    commit + push, and Argo CD syncs staging automatically.
```

---

## 🔁 Sync behaviour

| Env      | Sync policy            | Rationale                          |
|----------|------------------------|------------------------------------|
| dev      | automated + self-heal  | fast feedback, auto-correct drift  |
| staging  | automated              | mirrors prod, validates promotion  |
| prod     | manual sync / approval | controlled, audited rollouts       |

Rollback = `git revert` the offending commit → Argo CD reconciles back.

---

## 👤 Author

**Brain Eldin** — Cloud & DevOps Engineer
[GitHub](https://github.com/eldinbrain97) · [LinkedIn](https://www.linkedin.com/in/braineldin)
