# Ethereum Helm Charts

Ethereum Helm charts for Kubernetes — choose your `elc` and `clc` client pair and deploy to K8S. Supports `aws`, `azure`, and `local` providers.

This currently **only** supports beacon nodes, not validators.

## Values

| Key      | Type   | Default     | Description |
|----------|--------|-------------|-------------|
| provider | string | `"local"`   | Cloud provider: `local`, `aws`, `azure` |
| network  | string | `"sepolia"` | Ethereum network |
| env      | string | `"dev"`     | Environment label |
| elc      | string | `"besu"`    | Execution layer client: `besu`, `geth`, `nethermind` |
| clc      | string | `"teku"`    | Consensus layer client: `teku`, `lighthouse`, `lodestar`, `nimbus`, `prysm` |

## Examples structure

Values files are split into two layers that are composed together:

```
examples/
  clients/              # client images + global.elc/clc — shared across all networks
    besu-teku.yaml
    besu-lighthouse.yaml
    besu-lodestar.yaml
    besu-nimbus.yaml
    besu-prysm.yaml
    geth-teku.yaml
    nethermind-teku.yaml
  mainnet/base/         # storage class, tolerations, affinity for mainnet
    aws.yaml            # AWS EKS (gp3/xfs, 1000Gi ELC / 250Gi CLC)
    aws_m6a.yaml        # AWS EKS m6a instances (amd64 affinity + resource limits)
    azure.yaml          # AKS (Premium_LRS)
    local.yaml          # minimal storage for local development
  sepolia/base/         # same provider structure, smaller disks for testnet
    aws.yaml            # 500Gi ELC / 100Gi CLC
    azure.yaml
    local.yaml
```

### Requirements
1. You need `kube-prometheus-stack` or equivalent that installs the `ServiceMonitor` CRDs

```
helm install [RELEASE_NAME] oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack
```

2. Optional, only for [snapshots](#snapshots-and-restore): [SnapScheduler](https://backube.github.io/snapscheduler/), plus the `VolumeSnapshot` CRDs and a snapshot controller. AKS ships the CRDs and controller. On EKS, install the `snapshot-controller` add-on.

```
helm repo add backube https://backube.github.io/helm-charts/
helm install snapscheduler backube/snapscheduler -n snapscheduler --create-namespace
```

### Install from the Helm repository

The chart is published to a Helm repository on each release, so you can install it without cloning this repo:

```bash
helm repo add ethereum https://consensys-incorporated.github.io/ethereum-helm-charts
helm repo update
helm search repo ethereum
```

The commands below use the local `./charts/ethereum-helm-charts` path. To use the published chart instead, replace it with `ethereum/ethnode` and add `--version <x.y.z>` to pin a release. The `--values` files under [examples/](examples/) live in this repo, so you'll still need copies of them.

### Release

Bump `version` in [charts/ethereum-helm-charts/Chart.yaml](charts/ethereum-helm-charts/Chart.yaml), merge to `master`, then push a matching tag (e.g. `git tag 0.2.0 && git push origin 0.2.0`). The release workflow fails if the tag and chart version differ. It packages the chart, attaches it to a GitHub release and updates `index.yaml` on `gh-pages`.

### Render / test the charts

Always pass the provider base first, then the client combo on top:

**local**
```
helm template jf ./charts/ethereum-helm-charts \
  --namespace ethereum --create-namespace \
  --values ./examples/mainnet/base/local.yaml \
  --values ./examples/clients/besu-teku.yaml
```

**aws**
```
helm template jf ./charts/ethereum-helm-charts \
  --namespace ethereum --create-namespace \
  --values ./examples/mainnet/base/aws.yaml \
  --values ./examples/clients/besu-nimbus.yaml
```

**azure**
```
helm template jf ./charts/ethereum-helm-charts \
  --namespace ethereum --create-namespace \
  --values ./examples/mainnet/base/azure.yaml \
  --values ./examples/clients/besu-teku.yaml

helm template jf ./charts/ethereum-helm-charts \
  --namespace ethereum --create-namespace \
  --values ./examples/mainnet/base/azure.yaml \
  --values ./examples/clients/geth-teku.yaml

helm template jf ./charts/ethereum-helm-charts \
  --namespace ethereum --create-namespace \
  --values ./examples/mainnet/base/azure.yaml \
  --values ./examples/clients/nethermind-teku.yaml
```

## Snapshots and restore

On `aws` and `azure`, the chart can snapshot the elc and clc disks on a schedule using [SnapScheduler](https://backube.github.io/snapscheduler/), and can create a disk from one of those snapshots. SnapScheduler isn't a dependency of the chart. Install it in the cluster yourself (see [Requirements](#requirements)), the same way as kube-prometheus-stack for the ServiceMonitor. Without it, a release with snapshots turned on fails with `no matches for kind "SnapshotSchedule"`. [besu-kubernetes](https://github.com/Consensys-Incorporated/besu-kubernetes) uses the same `snapshot` / `restore` values.

You usually only snapshot one source-of-truth node per network, then restore other nodes from it to skip the initial sync.

**Taking snapshots.** Turn it on in `global`, which covers both clients:

```yaml
global:
  snapshot:
    enabled: true
    schedule: "@daily"          # @hourly | @daily | @weekly
```

For each client this creates:
- a `<name>-vsc` VolumeSnapshotClass for the disk's CSI driver (`ebs.csi.aws.com` or `disk.csi.azure.com`). On AWS the snapshots are tagged with the node's name, network, client, storage format and sync mode;
- a `<name>-vss` SnapshotSchedule. It keeps snapshots for a week (`expires: 168h`), and at most 10;
- a `schedule/<hourly|daily|weekly>: enabled` label on the PVC, which the schedule selects on. That's why only the three shortcuts work: a cron string isn't a valid label.

Check it with `kubectl get snapshotschedule -n <namespace>` (`status.nextSnapshotTime`) and `kubectl get volumesnapshot -n <namespace>`. A new snapshot isn't usable straight away. The cloud copies the data in the background, and you can only restore from it once `READYTOUSE` is `true`. Snapshots are crash-consistent, since they're taken while the clients are running.

**Restoring a disk.** Set the snapshot per client:

```yaml
elc:
  restore:
    enabled: true
    snapshot: <volumesnapshot-name>   # a ready VolumeSnapshot in the release namespace
clc:
  restore:
    enabled: true
    snapshot: <volumesnapshot-name>
```

The snapshot becomes the PVC's `dataSource`. Kubernetes only uses it when the PVC is created, so it applies to a new release, or after you delete the existing PVC. The restored node has to run the same client and storage format as the node the snapshot came from.

See [SnapScheduler usage](https://backube.github.io/snapscheduler/usage.html) and [Kubernetes volume snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/).

## ArgoCD / GitOps

Use an ApplicationSet with the git file generator to manage N nodes from inventory files. The ApplicationSet layers the provider base on top of the chart, and each node file supplies the client selection:

```yaml
# argocd/ethereum/nodes/mainnet/node-1.yaml
name: eth-mainnet-node-1
base: aws      # maps to examples/mainnet/base/aws.yaml
elc: besu
clc: teku
```

See the [protocols-eth-argocd](https://github.com/Consensys-Incorporated/protocols-eth-argocd) repo for the full ApplicationSet configuration.

## TODO
- support for validators
- support w3s
