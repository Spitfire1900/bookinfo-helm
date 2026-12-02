# bookinfo-helm

A Helm chart for the [Istio Bookinfo](https://istio.io/latest/docs/examples/bookinfo/)
sample application, packaged from the official manifests in
[istio/istio](https://github.com/istio/istio/tree/1.32.1/samples/bookinfo/platform/kube)
(v1.32.1).

The chart deploys all six Bookinfo workloads (`productpage-v1`, `details-v1`,
`ratings-v1`, `reviews-v1/v2/v3`) into a single release.

## Istio ambient mesh

By default (`ambient: true` in `values.yaml`), every pod gets the
`istio.io/dataplane-mode: ambient` label, so on a cluster running Istio with
the **ambient profile** (`istio-cni` + `ztunnel`) the workloads are enrolled
in the mesh automatically — no sidecars, mTLS via ztunnel.

Set `--set ambient=false` to deploy without mesh enrollment.

## Install

Requires Helm 3.6+ and an Istio ambient-profile installation.

```sh
helm repo add ... # or clone this repo
helm install bookinfo . -n bookinfo --create-namespace --wait
```

Helm creates the `bookinfo` namespace (`--create-namespace`).

## Validate

```sh
kubectl get pods -n bookinfo
kubectl port-forward -n bookinfo deploy/productpage-v1 9080:9080
curl localhost:9080/productpage   # -> 200, Book Reviews section
kubectl logs -n istio-system ds/ztunnel | grep bookinfo
```

## Values

| Key | Default | Description |
|---|---|---|
| `ambient` | `true` | Label pods for Istio ambient enrollment |

## Uninstall

```sh
helm uninstall bookinfo -n bookinfo && kubectl delete ns bookinfo
```
