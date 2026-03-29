# Harness GitOps Fleet Management

GitOps-driven hub/spoke fleet management for Harness GitOps Agents using ArgoCD ApplicationSets. Supports agent-on-spoke and hub-managed deployment models with automated secret management via External Secrets Operator (ESO).

---

## Repository Structure

```
charts/
  harness-gitops-agent-bootstrap/   # Helm chart: CR + gitops-helm runtime wrapper
  harness-gitops-agent-controller/  # Helm chart: Go operator (registers agents in Harness API)
  application-sets/                 # Generic ApplicationSet factory chart
  fleet-secret/                     # Helm chart: ExternalSecret resources (API keys, cluster certs)
fleet-bootstrap/
  hub-managed/                      # Model 2 values files (one per spoke)
  harness-secrets/                  # Per-cluster secret config (one YAML per cluster)
gitops-apps/
  Team1/                            # Model 1 app manifests (deployed to spoke)
  Team2/                            # Model 2 app manifests (deployed via hub ArgoCD)
harness-bootstrap.yaml              # Root ApplicationSet — applied manually on hub
harness-hub-agents.yaml             # Model 2 ApplicationSet — applied manually on hub
harness-eso-secrets.yaml            # ESO secrets ApplicationSet — applied manually on hub
```

---

## Secret Management with External Secrets Operator

All secrets (Harness API key, cluster registration credentials) are managed by ESO, pulling from a central secrets backend (AWS Secrets Manager, GCP Secret Manager, or HashiCorp Vault). Terraform provisions the secrets backend, SecretStore, and populates cluster credentials automatically during cluster creation.

### Sync-Wave Order

| Wave | Component | What it does |
|---|---|---|
| 1 | `external-secrets` | Installs ESO operator + CRDs on target cluster |
| 5 | `harness-eso-secrets` | Creates ExternalSecret CRs for API key + cluster registration |
| 10 | `harness-agent-controller` | Deploys the Go operator |
| 20 | `harness-agent-bootstrap` | Deploys CR + agent runtime |

### Per-Cluster Configuration

Each cluster that needs secrets gets a YAML file in `fleet-bootstrap/harness-secrets/`:

```yaml
clusterName: spoke-1
namespace: harness-agent
destinationCluster: hub

secretStore:
  enabled: false                              # true if creating a SecretStore per cluster
  kind: ClusterSecretStore
  name: "<YOUR_SECRET_STORE_NAME>"

apiKey:
  targetSecretName: harness-api-key-secret
  secretManagerKey: "<YOUR_SECRET_MANAGER_KEY>"

clusterRegistration:
  enabled: true
  server: remote
  secretManagerSecretName: "<YOUR_CLUSTER_SECRET_KEY>"
```

To add a new cluster, copy `spoke-example.yaml`, fill in the values, and commit. The ApplicationSet picks it up automatically.

---

## Model 1 — Agent and Workloads on Spoke

The hub deploys both the Harness GitOps agent controller and the agent runtime directly onto the spoke cluster. The spoke runs its own ArgoCD instance and manages its own workloads independently.

```
Hub ApplicationSets (harness-agent ns)
  ├── harness-agent-controller-default  →  deploys operator chart to spoke
  └── harness-agent-bootstrap-default   →  deploys CR + gitops-helm to spoke

Spoke (harness-agent ns)
  ├── HarnessGitopsAgent CR             →  controller registers agent in Harness API
  ├── Secret: <spoke>-agent-token       →  written by controller (GITOPS_AGENT_TOKEN)
  ├── ArgoCD instance                   →  connects to Harness as the spoke agent
  └── gitops-agent pod                  →  reads token from local secret
```

### How it works

1. Apply `harness-bootstrap.yaml` and `harness-eso-secrets.yaml` to hub.
2. ESO creates `harness-api-key-secret` on the spoke (via ExternalSecret).
3. The operator deploys to clusters with `enable_controller: "true"`.
4. The bootstrap chart deploys to clusters with `enable_agent: "true"`.
5. The operator reconciles the CR, registers the agent in Harness, and writes `<spoke>-agent-token`.

### Spoke cluster secret labels

These labels are stored in the secrets backend (in the `addons` JSON field) and applied automatically by the ExternalSecret:

```yaml
labels:
  argocd.argoproj.io/secret-type: cluster
  enable_controller: "true"
  enable_agent: "true"
  fleet_member: spoke
```

---

## Model 2 — Hub-Managed Agent, Workloads on Spoke

The hub runs the ArgoCD runtime in a dedicated namespace (`harness-agent-<clusterName>`). The spoke cluster is registered as a destination inside that ArgoCD instance. Workloads are deployed to the spoke, but the control plane and all secrets stay on the hub.

```
Hub (harness-agent ns)
  └── harness-hub-agents ApplicationSet
        └── agent-spoke-2 Application
              └── deploys to harness-agent-spoke-2 ns on hub:
                    ├── HarnessGitopsAgent CR
                    ├── Secret: spoke-2-agent-token
                    ├── ArgoCD instance (isolated)
                    └── gitops-agent pod
```

### Values file per spoke (`fleet-bootstrap/hub-managed/<clusterName>-agent.yaml`)

```yaml
clusterName: spoke-2

harnessAgent:
  enabled: true
  spec:
    name: "spoke2-agent"
    operator: "ARGO"
    scope: "PROJECT"
    type: "MANAGED_ARGO_PROVIDER"
    projectId: "<YOUR_HARNESS_PROJECT_ID>"
    apiKeySecretRef: "harness-api-key-secret"
    tokenSecretRef: "spoke-2-agent-token"

gitopsAgent:
  argo-cd:
    crds:
      install: false
    configs:
      cm:
        cluster.inClusterEnabled: "false"
  harness:
    argocdHarnessPlugin:
      enabled: false
```

---

## Model Comparison

| | Model 1 | Model 2 |
|---|---|---|
| Agent runtime location | Spoke | Hub (isolated namespace) |
| Secrets location | Spoke | Hub only |
| Spoke access required | Full (controller + agent) | Destination cluster only |
| CRD install on spoke | Yes | No (reuses hub CRDs) |
| Best for | Full autonomy per spoke | Centralised control, secrets never leave hub |

---

## Bootstrap

1. Provision infrastructure with Terraform (creates clusters, secrets backend, SecretStore, and populates cluster credentials).
2. Apply the three ApplicationSets to the hub:

```bash
kubectl apply -f harness-eso-secrets.yaml
kubectl apply -f harness-bootstrap.yaml
kubectl apply -f harness-hub-agents.yaml    # if using Model 2
```

3. Add new clusters by creating a YAML file in `fleet-bootstrap/harness-secrets/` and committing.

---

## Known Issues & Gotchas

- **`apiKeySecretRef` is namespace-scoped**: The controller reads the API key secret from the CR's namespace. ESO solves this by syncing the secret into every required namespace automatically.
- **ArgoCD CRD conflict**: Running a second ArgoCD instance on the hub requires `crds.install: false` in the gitops-helm values.
- **Cluster cert rotation**: When certificates rotate, update the secret in the backend. ESO syncs the new certs based on `refreshInterval`.
- **ESO on cluster-0**: ESO on the hub is provisioned by Terraform. The `harness-bootstrap` ApplicationSet deploys ESO to spoke clusters automatically at sync-wave 1.
