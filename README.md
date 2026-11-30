# telemetry-demo

This repository holds the OpenTelemetry configuration of a demo application, managed with GitOps.
Argo CD syncs everything in it, except `workloads/`, into the namespace `observability` of the cluster.
The `policies/` directory holds `TelemetryPolicy` files copied from telemetry recommendations.

## Topology

```
OpenShift Logging (ClusterLogForwarder) ──────────────┐
shop workloads ─────► otel-agent-shop ────────────────┼─► otel-gateway ─► debug exporter
payments workloads ─► otel-agent-payments ────────────┘
```

- `collector/otel-gateway.yaml`: the gateway. It receives OTLP over gRPC (4317) and HTTP (4318) and exports to `debug` only.
- `collector/otel-agent-shop.yaml` and `collector/otel-agent-payments.yaml`: one agent per application. Each receives OTLP and forwards logs and traces to `otel-gateway-collector.observability.svc:4317`.
- `advisor/telemetry-advisor.yaml`: the TelemetryAdvisor. Its selector is empty, so it analyzes all three collectors. It samples 5% of their records over 30 minutes.
- `policies/`: the TelemetryPolicies. A policy for an agent drops the records there, before they reach the gateway.
- `workloads/`: telemetrygen Deployments that stand in for the applications (below).

The ClusterLogForwarder that sends the cluster's own logs to the gateway's OTLP/HTTP receiver is not in this repository. Its service account and permissions are specific to the cluster.

## Workloads

The workloads live in their own namespaces, `shop` and `payments`, outside the namespace Argo CD manages. So the Argo CD Application excludes them, and they are applied with `oc`:

```yaml
spec:
  source:
    path: .
    directory:
      recurse: true
      exclude: 'workloads/*'
```

```
oc apply -f workloads/
```

| Deployment | Namespace | Signal | Rate | Records |
|---|---|---|---|---|
| `frontend-probe-logs` | `shop` | logs | 50/s | `GET /healthz 200 0.002s kube-probe/1.31` |
| `frontend-order-logs` | `shop` | logs | 1/s | `order placed id=1042` |
| `checkout-healthz-traces` | `shop` | traces | 5 spans/s | service `checkout`, route `/healthz` |
| `checkout-order-traces` | `shop` | traces | 2 spans/s | service `checkout`, route `/orders` |
| `payments-probe` | `payments` | traces | 5 spans/s | service `payments`, route `/readyz` |
| `payments-api` | `payments` | logs | 50/s | `payment cache refreshed`, severity Info |

The advisor reports a pattern only when it holds at least 1% of a collector's sampled bytes. The rates are high enough for the shop and payments patterns to clear that floor on their agent and on the gateway, next to the cluster's own logs.

The `order placed id=1042` logs also hold about 1% of `otel-agent-shop`'s log bytes, so the advisor reports them there as a Medium-risk finding. This is the demo's example of a finding a person should not drop: they are business records, not noise. The advisor applies nothing by itself; a policy exists only when someone reviews a recommendation and commits its manifest to `policies/`.

## Reset to the clean start

The reset removes the advisor and the policies. It keeps the collectors and the workloads.

```
git pull --ff-only origin main
git rm --ignore-unmatch advisor/telemetry-advisor.yaml 'policies/advisor-*.yaml'
git commit -m "Remove the telemetry advisor and its policies, so that the demo starts from a clean state." -- advisor/ policies/
git push origin main
```

Then press Refresh on the Argo CD Application. Argo CD prunes the advisor and the policies. Deleting the advisor also deletes its recommendations.

- `policies/.gitkeep`, `collector/` and `workloads/` stay.
- The model Secret named in the advisor is created on the cluster and never committed. The reset does not touch it.

To start the demo, restore `advisor/telemetry-advisor.yaml` from the commit before the reset, then commit and push it. `<reset-commit>` is the reset's commit; `git log --format=%h -1 -- advisor/` prints it.

```
git checkout <reset-commit>~1 -- advisor/telemetry-advisor.yaml
git commit -m "Add the telemetry advisor again, so that the demo starts." -- advisor/telemetry-advisor.yaml
git push origin main
```

Then press Refresh on the Argo CD Application.
