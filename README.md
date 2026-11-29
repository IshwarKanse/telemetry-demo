# telemetry-demo

This repository holds the OpenTelemetry configuration of a demo application, managed with GitOps.
Argo CD syncs everything in it into the namespace `observability` of the cluster.
The `policies/` directory holds `TelemetryPolicy` files copied from telemetry recommendations.
