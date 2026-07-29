# Enable .NET auto-instrumentation on AKS Windows worker nodes

This example enables the Splunk Distribution of OpenTelemetry .NET
auto-instrumentation for workloads running on Windows worker nodes in an
Azure Kubernetes Service (AKS) cluster. Both .NET (Core) 6+ and
.NET Framework 4.6.2+ workloads are covered by the same injection.

## Prerequisites

- AKS cluster with at least one **Windows Server 2022 (`ltsc2022`)**
  node pool (Windows Server 2019 is retired on AKS as of 2026-03-01
  and is not supported).
- A Linux system node pool (the OpenTelemetry Operator itself runs on
  Linux).
- Chart version that ships the operator with Windows-aware .NET
  injection support (see the chart CHANGELOG entry for
  `feat/windows-aks-dotnet-support`).

## How it works

- The chart installs the OpenTelemetry Operator with an
  `Instrumentation` CR whose `spec.dotnet.image` is a **multi-OS
  manifest list**. Kubernetes pulls the `linux/amd64` variant on Linux
  nodes and the `windows/amd64` variant on Windows nodes automatically —
  the values-file entry is a single `image:`.
- When you annotate a Windows Deployment with
  `instrumentation.opentelemetry.io/inject-dotnet: "true"`, the operator
  mutating webhook detects the Windows target (via the pod's
  `nodeSelector: kubernetes.io/os=windows`), injects a Windows-native
  init container that runs `xcopy` to stage the payload onto a shared
  `emptyDir` at `C:\otel-auto-instrumentation-dotnet`, and sets both
  the `CORECLR_*` and `COR_*` profiler env-var families so the same
  injection covers .NET (Core) and .NET Framework workloads.

## Values

See `windows-dotnet-values.yaml` in this directory. Nothing about the
`dotnet:` block is Windows-specific — the multi-OS manifest handles
per-node resolution.

## Sample workload

See `sample-windows-deployment.yaml`. Note:

- `nodeSelector: kubernetes.io/os: windows` — required for scheduling
  and for the operator to auto-detect the runtime.
- `instrumentation.opentelemetry.io/inject-dotnet: "true"` — enables
  injection.
- No explicit
  `instrumentation.opentelemetry.io/otel-dotnet-auto-runtime` annotation
  is needed. If you want to force it, set it to `win-x64`.

## Verifying

After the pod starts, verify the init container completed successfully:

```
kubectl logs <pod> -c opentelemetry-auto-instrumentation-dotnet
kubectl get pod <pod> -o jsonpath='{.spec.containers[0].env}' | jq .
```

You should see `CORECLR_PROFILER_PATH`,
`C:\otel-auto-instrumentation-dotnet\win-x64\OpenTelemetry.AutoInstrumentation.Native.dll`,
and the matching `COR_PROFILER_PATH` for Framework support.

Spans should arrive at the collector; check the ingest side (Splunk
Observability Cloud APM) for the service name you set in the workload.

## Known caveats

- The Windows image is large (~1.5–2 GB compressed, required by
  `windows/servercore:ltsc2022` for .NET Framework support). The first
  pod on a given Windows node will incur a multi-GB pull; consider
  pre-pulling via a DaemonSet for latency-sensitive rollouts.
- PVCs are supported on AKS Windows nodes via Azure Disk / Files CSI,
  but the default `emptyDir` is recommended and sufficient here.
- The operator does not propagate Linux-style `runAsUser` /
  `runAsGroup` from the app container onto the injected init container
  when the target is Windows; set
  `spec.initContainerSecurityContext.windowsOptions` on the
  Instrumentation CR if you need a specific Windows security context.
