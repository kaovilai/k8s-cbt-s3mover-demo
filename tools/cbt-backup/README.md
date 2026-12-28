# CBT Backup Tool

A backup tool for Kubernetes block volumes using Changed Block Tracking (CBT).

## Overview

This tool creates VolumeSnapshots of Kubernetes PVCs and backs up block-level data to S3-compatible storage. It's designed to work with the CSI SnapshotMetadata service for incremental backups.

## Current Status

✅ **Implemented:**
- Kubernetes VolumeSnapshot creation and management
- S3/MinIO client for backup storage
- Block device reader/writer
- Backup metadata structures
- CLI with create and list commands
- Full gRPC client for CSI SnapshotMetadata service
- GetMetadataDelta RPC for incremental backups (uses CSI snapshot handles)
- GetMetadataAllocated RPC for full backups
- Block data upload to S3

See [`pkg/metadata/cbt_client.go`](pkg/metadata/cbt_client.go) for detailed implementation notes.

## Building

```bash
# Install dependencies
go mod download

# Build
go build -o cbt-backup ./cmd

# Or use Docker
docker build -t cbt-backup:latest .
```

## Usage

### Create a Backup

These commands assume the in-cluster environment described in
[Running in Kubernetes](#running-in-kubernetes), where the PVC is attached at `/dev/xvda`
and `S3_ACCESS_KEY`/`S3_SECRET_KEY` are set. Outside a cluster, `create` also needs
`--kubeconfig`.

```bash
# Full backup
./cbt-backup create \
  --pvc block-writer-data \
  --namespace cbt-demo \
  --device /dev/xvda

# Incremental backup
./cbt-backup create \
  --pvc block-writer-data \
  --base-snapshot block-snapshot-1 \
  --namespace cbt-demo \
  --device /dev/xvda
```

### Base Snapshot Requirement

`--base-snapshot` must name a VolumeSnapshot that still exists in the cluster. The tool
resolves that snapshot's CSI handle from the VolumeSnapshot and VolumeSnapshotContent at
backup time; it does not store a handle for an already-deleted VolumeSnapshot.

Drivers that compute deltas from the base snapshot (for example Ceph RBD, "Case 2" in the
Velero block data mover design) fail `GetMetadataDelta` once the base is gone. The
API-level CSI handle support from PR #180 removes the need for the VolumeSnapshot object
in the API; it does not remove the driver's requirement that the snapshot itself exist.

### List Backups

```bash
./cbt-backup list
```

## Command-Line Flags

### Common Flags

- `--namespace, -n`: Kubernetes namespace (default: "cbt-demo")
- `--s3-endpoint, -e`: S3 endpoint (default: "minio.cbt-demo.svc.cluster.local:9000")
- `--s3-access-key, -a`: S3 access key (default: `S3_ACCESS_KEY` environment variable; empty if unset)
- `--s3-secret-key, -k`: S3 secret key (default: `S3_SECRET_KEY` environment variable; empty if unset)
- `--s3-bucket, -B`: S3 bucket name (default: "snapshots")
- `--s3-use-ssl`: Use SSL for S3 connections (default: false)

### Backup Flags

- `--pvc, -p`: PVC name to backup (required)
- `--snapshot, -s`: Snapshot name (auto-generated if not provided)
- `--base-snapshot, -b`: Base snapshot for incremental backup
- `--device, -d`: Block device path; required to upload block data
- `--metadata-only`: Record the CBT block list without uploading block data (the result is not restorable)
- `--block-size`: Block size in bytes (default: 1048576 = 1MB)
- `--kubeconfig`: Path to kubeconfig file
- `--snapshot-class`: VolumeSnapshotClass name (default: "csi-hostpath-snapclass")
- `--cbt-endpoint`: gRPC endpoint override (skips SnapshotMetadataService discovery)
- `--service-account`: Service account used to request the CBT token (default: "cbt-backup-sa")

## S3 Storage Layout

```
s3://snapshots/
├── metadata/
│   └── <snapshot-name>/
│       ├── manifest.json      # Snapshot metadata
│       ├── blocks.json         # Block list
│       └── chain.json          # Dependency chain
└── blocks/
    └── <snapshot-name>/
        └── block-<offset>-<size>  # Block data
```

## Metadata Structures

### Manifest (`manifest.json`)

```json
{
  "name": "block-snapshot-1",
  "namespace": "cbt-demo",
  "pvcName": "block-writer-data",
  "timestamp": "2025-01-15T10:30:00Z",
  "volumeSize": 2147483648,
  "isIncremental": false,
  "totalBlocks": 2048,
  "totalSize": 2147483648,
  "blockSize": 1048576,
  "volumeMode": "Block",
  "csiDriver": "hostpath.csi.k8s.io"
}
```

### Block List (`blocks.json`)

```json
{
  "blocks": [
    {"offset": 0, "size": 1048576},
    {"offset": 1048576, "size": 1048576}
  ]
}
```

### Chain (`chain.json`)

```json
{
  "snapshotName": "block-snapshot-2",
  "baseSnapshotName": "block-snapshot-1",
  "isIncremental": true,
  "dependencies": ["block-snapshot-1"]
}
```

## Running in Kubernetes

The Job must run privileged as root to open the raw block device. The image
itself keeps its non-root default (UID 1000). See
[`manifests/backup-restore/backup-job.yaml`](../../manifests/backup-restore/backup-job.yaml)
for the working manifest. It requires the service account and RBAC in
[`manifests/backup-restore/rbac.yaml`](../../manifests/backup-restore/rbac.yaml).

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: cbt-backup
  namespace: cbt-demo
spec:
  backoffLimit: 0
  template:
    spec:
      serviceAccountName: cbt-backup-sa
      restartPolicy: Never
      containers:
      - name: backup
        image: cbt-backup:latest
        imagePullPolicy: IfNotPresent
        command:
        - /usr/local/bin/cbt-backup
        - create
        - --pvc=block-writer-data
        - --namespace=cbt-demo
        - --device=/dev/xvda
        env:
        - name: S3_ACCESS_KEY
          valueFrom:
            secretKeyRef:
              name: minio-credentials
              key: root-user
        - name: S3_SECRET_KEY
          valueFrom:
            secretKeyRef:
              name: minio-credentials
              key: root-password
        volumeDevices:
        - name: data-volume
          devicePath: /dev/xvda
        securityContext:
          privileged: true
          runAsUser: 0
      volumes:
      - name: data-volume
        persistentVolumeClaim:
          claimName: block-writer-data
```

## Development

### Package Structure

- `cmd/`: CLI entry point
- `pkg/snapshot/`: Kubernetes VolumeSnapshot operations
- `pkg/s3/`: S3/MinIO client
- `pkg/blocks/`: Block device reader/writer
- `pkg/metadata/`: Backup metadata and CBT client

### Testing

```bash
# Run tests
go test -v ./...

# Run with race detector
go test -race ./...
```

## Future Enhancements

- [ ] Block compression (gzip, zstd)
- [ ] Encryption at rest
- [ ] Parallel block uploads
- [ ] Progress bars
- [ ] Retry logic with exponential backoff
- [ ] Deduplication across snapshots
- [ ] Support for multiple PVCs
- [ ] Backup scheduling
- [ ] Prometheus metrics

## Contributing

See the main project [README.md](../../README.md) for contributing guidelines.

## License

MIT License - See [LICENSE](../../LICENSE) for details.
