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

**What a release owns.** Each client has its own disk, and the chart owns its PVC, so the disk's size, source snapshot and lifetime all come from the values:

```
ethnode release
  ├─ elc (and the same again for clc)
  │    ├─ PVC <name>-pvc                   size: elc.storage.size, created from: elc.restore.snapshot
  │    │    └─ cloud disk
  │    ├─ StorageClass <name>-storage
  │    └─ VolumeSnapshotClass <name>-vsc, SnapshotSchedule <name>-vss   (global.snapshot.enabled)
  └─ clc ...
```

`<name>` is the client's resource name, for example `dev-elc-bu-tk-sepolia-t`. List the PVCs with `kubectl get pvc -n <namespace>`.

### Taking snapshots

Turn it on in `global`, which covers both clients:

```yaml
global:
  snapshot:
    enabled: true
    schedule: "0 20 * * *"       # cron, evaluated in UTC; or @hourly | @daily | @weekly (the default)
    retention:
      expires: "168h"            # the defaults: delete after a week, keep at most 10
      maxCount: 7
```

For each client this creates a `<name>-vss` SnapshotSchedule for its PVC and a `<name>-vsc` VolumeSnapshotClass for the disk's driver. The class is incremental on Azure, which Premium SSD v2 and Ultra Disk require. On AWS the snapshots are tagged with the node's name, network and client. To use an existing class instead, set `global.snapshot.snapshotClassName`. `global.snapshot.labels` adds labels to the snapshots. See [SnapScheduler usage](https://backube.github.io/snapscheduler/usage.html) for the schedule and retention options.

Check it with `kubectl get snapshotschedule -n <namespace>` (`status.nextSnapshotTime`) and `kubectl get volumesnapshot -n <namespace>`.

- **A snapshot isn't usable straight away.** The cloud copies the data in the background, and you can only restore from a snapshot once its `READYTOUSE` is `true`. On a 50Gi Azure Premium SSD v2 disk this took between 3.5 and 10 minutes. Larger disks take longer.
- **Snapshots are crash-consistent.** They're taken while the clients are running, as if the power were pulled.

**Taking a manual snapshot.** If you need a snapshot outside the schedule, for example just before a risky change, create a `VolumeSnapshot` of the client's PVC with the same class:

```bash
kubectl apply -f - <<YAML
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: <name>-manual-$(date -u +%Y%m%d%H%M)
  namespace: <namespace>
spec:
  volumeSnapshotClassName: <name>-vsc      # or your global.snapshot.snapshotClassName
  source:
    persistentVolumeClaimName: <name>-pvc
YAML
kubectl -n <namespace> get volumesnapshot -w      # wait for READYTOUSE true
```

SnapScheduler doesn't manage manual snapshots, so retention doesn't delete them. Delete them yourself with `kubectl delete volumesnapshot` when you no longer need them.

### Restoring from a snapshot

Pick a snapshot with `READYTOUSE` `true` (`kubectl get volumesnapshot -n <namespace>`). The client you restore into must be the same client, with the same storage format, as the one the snapshot came from, and its disk must be at least as big as the snapshot.

*Example 1: a new node from a snapshot*, e.g. to replace a lost node or add one without a long sync. Set the snapshot per client. It can be one the schedule took or a manual one:

```yaml
elc:
  restore:
    enabled: true
    snapshot: <elc-volumesnapshot-name>
clc:
  restore:
    enabled: true
    snapshot: <clc-volumesnapshot-name>
```

Install the release. Each PVC is created from its snapshot, and the clients start at the snapshot's block and sync the rest from their peers.

*Example 2: a node's data is corrupt.* Don't repair it in place. Remove the node (`helm uninstall`, or remove it from your GitOps repo), which deletes its PVCs and disks, then add it back as in example 1 from an earlier snapshot.

After a restore, leave `restore` set. Kubernetes ignores it once the PVC exists (a PVC's source can't change), so the node runs, snapshots and upgrades as normal.

### Growing and deleting the disks

- **Growing.** Raise `elc.storage.size` or `clc.storage.size` and upgrade. The PVC is patched, and the cloud grows the disk and filesystem (`storage.allowVolumeExpansion` is `true` by default). Disks can only grow. If the resize fails at the cloud (for example a quota), fix that and grow the PVC by hand with `kubectl patch pvc <name>-pvc -p '{"spec":{"resources":{"requests":{"storage":"<size>"}}}}'`, keeping the value at the same size.
- **Deleting.** Removing the release deletes its PVCs and disks with it (`storage.reclaimPolicy: Delete`), along with the StorageClasses, snapshot classes and schedules. The VolumeSnapshots it took are kept, because they're backups: delete them with `kubectl delete volumesnapshot`.

See [Kubernetes volume snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/).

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
