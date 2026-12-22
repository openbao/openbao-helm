## Unreleased

- feat(images): add a global registry override and snapshot-agent registry option, preserving existing references when unset. Extra init and sidecar containers opt in with a map-valued image. Optional image digest pinning overrides the tag.
- feat(server): support additional per-pod persistent volume claim templates.
- feat(telemetry): expose ServiceMonitor target and metric relabeling lists.

## 0.30.9

- chore: bump OpenBao to v2.7.4
- chore: bump openbao-snapshot-agent to v0.5.0

## 0.30.8

- chore: bump OpenBao to v2.7.3

## 0.30.7

- feat: Add trafficDistribution support to all services
- chore: Remove legacy GKE test infrastructure and fix Helm 4 CI compatibility
- security: Update CI runtimes to address the eMudhra CA compromise

## 0.30.6

- fix: ArtifactHub changes annotation

## 0.30.5

- chore: bump OpenBao to v2.7.2

## 0.30.4

- fix(grafana/dashboard): add Namespace variable (#252)

## 0.30.3

- fix(chart): ensure name uniqueness for clusterrolebinding resources (#243)
- fix(deps): Update injector to v1.7.6

## 0.30.2

- chore: bump OpenBao to v2.7.1

## 0.30.1

- ocm: remove openbao-hsm-ubi-image reference

## 0.30.0

- BREAKING: Standalone storage backend changed to PebbleDB, manual migration required
- chore: Bump OpenBao to v2.7.0
- feat: Sign Helm charts using GPG
- feat: Sign Helm OCI images using Cosign keyless
- feat(snapshot-agent): support resource-specific metadata

## 0.29.6

- chore: bump OpenBao to v2.6.3

## 0.29.5

- fix(snapshotagent-cronjob): use the correct labelname as per k8s documentation (#231)
- fix(snapshot): update to 0.4.5 (#230)

## 0.29.4

- feat: Allow setting nodeSelector and affinity for snapshot-agent cronjob pod
- chore(snpashotAgent): update to v0.4.4
- fix(chart): fix invalid yaml syntax in statefulset definition

## 0.29.3

- fix: ConcurrencyPolicy for snapshot-agent's CronJob
- fix(chart): remove obsolete PodSecurityPolicy support
- chore(openshift): use UBI image for csi agent

## 0.29.2

- chore: bump OpenBao to v2.6.2
- feat: Support matchConditions for agent-injector webhook
- chore: update OpenBao Snapshot Agent to 0.4.1

## 0.29.1

- fix(snapshot-agent): fix namespace and token path configuration

## 0.29.0

- fix(httpRoute): template timeouts in rule
- chore: update openbao-snapshot-agent to version 0.4.0 and add additional configuration
- fix: allow using custom Secret keys for Snapshot Agent S3 credentials.
- fix: add global imagePullSecret to Snapshot CronJob
- fix(openshift): update readinessProbe to support horizontal scalability
- feat: apply server.statefulset.securityContext on helm test pod
- feat: Support bearerTokenFile for ServiceMonitor
- fix(openshift): use non certified quay.io ubi container image
- chore: update to openbao-csi-provider 2.0.3
- fix(chart): preserve custom BackendTLSPolicy validation hostname
- chore(chart): remove obsolete Kubernetes API and version compatibility checks

## 0.28.6

- chore: bump OpenBao to v2.6.1
- fix(csi): harden CSI provider security context
- ci(tests): update kubernetes version

## 0.28.5

- chore: bump OpenBao to v2.6.0

## 0.28.4

- docs: Update commented example with missing field
- chore: bump OpenBao to v2.5.5

## 0.28.3

- chore: Improve OpenShift annotations
- chore: bump OpenBao to v2.5.4

## 0.28.2

- fix: Switch to certified Red Hat registry images for OpenShift

## 0.28.1

- chore: Update to openbao-ubi 2.5.3 for OpenShift
- chore: Update to vault-k8s 1.7.2-ubi for OpenShift

## 0.28.0

- feat(server): template `extraContainers` and `extraInitContainers`

## 0.27.2

- chore: update to openbao 2.5.3
- chore: update to openbao-csi-provider 2.0.2

## 0.27.1

- feat: Allow configuring Grafana dashboard namespace

## 0.27.0

- feat: Make injector.external(Bao|Vault)Addr take precendence over global.external(Bao|Vault)Addr

## 0.26.3

- feat: Default to `runtimeDefault` Seccomp profile

## 0.26.2

- chore: Update OpenBao to version 2.5.2

## 0.26.1

- fix: add appProtocol on Service ports

## 0.26.0

- feat: Allow setting tolerations for snapshot-agent cronjob pod

## 0.25.7

- fix: Add job selector in Grafana dashboard

## 0.25.6

- Update OpenBao to version 2.5.1

## 0.25.5

- chore: update openbao-snapshot-agent

## 0.25.4

- fix: Add annotations for headless service

## 0.25.3

- fix: Add extraPorts to server Service in ha

## 0.25.2

- feat: Allow ServiceMonitor port and scheme change
- feat: Add extraPorts to server Service

## 0.25.1

- fix(snapshotAgent): change extraVolumes to list instead of object

## 0.25.0

- Update OpenBao to version 2.5.0

## 0.24.1

- fix(snapshotAgent): allow setting extraVolumeMounts, extraEnvironmentVars & extraSecretEnvironmentVars

## 0.24.0

- feat: add support for gateway-api httproute

## 0.23.5

- fix(snapshotAgent): set BAO_ADDR to active service when running a cluster

## 0.23.4

- fix(snapshotAgent): don't create service account if disabled

## 0.23.3

- fix(deps): switch injector to openbao-k8s with patched golang.org/x/crypto (CVE-2024-45337)

## 0.23.2

- fix(snapshotAgent): correct envFrom structure in CronJob template

## 0.23.1

- fix(tlsroute): fix example hosts format

## 0.23.0

- feat: added extraLabels on relevant services, fixing #123

## 0.22.2

- fix: add snapshotAgent security context to snapshot agent

## 0.22.1

- fix: add snapshotAgent resources to the templating, fixing #121

## 0.22.0

- feat: added [openbao-snapshot-agent](https://github.com/openbao/openbao-snapshot-agent) as cronjob to chart

## 0.21.2

- fix: Fix removed whitespace for extraObjects by @javex in https://github.com/openbao/openbao-helm/pull/114

## 0.21.1

- fix: do not produce empty annotations and consolidate general annotation handling in helpers file

## 0.21.0

- feat: add support for gateway-api tlsroutes

## 0.20.0

### Changes

- Set default value for podManagementPolicy to 'OrderedReady'

## 0.19.3

### Changes

- Update default image to `2.4.4`

## 0.19.2

### Changes

- fix(grafana): dashboard datasource by @CorentinPtrl

## 0.19.1

### Changes

- Security update to `2.4.3`

### Docs:

- Reintroduce `CHANGELOG.md`

## 0.19.0

### Changes

- chore: run helm-docs by @pree in https://github.com/openbao/openbao-helm/pull/95
- docs(values): clean up and improve values.yaml documentation by @kangetsu121 in https://github.com/openbao/openbao-helm/pull/96
- ci: allow pipeline to skip chart bump and release (#97) by @kangetsu121 in https://github.com/openbao/openbao-helm/pull/98
- feat: adding extraObjects to enable extra kubernetes manifest deployment by @venkatamutyala in https://github.com/openbao/openbao-helm/pull/99

**Full Changelog**: https://github.com/openbao/openbao-helm/compare/openbao-0.18.4...openbao-0.19.0

## 0.18.4

### Changes

- fix: namespace on mutatingwebhook by @swallimann-dinum in https://github.com/openbao/openbao-helm/pull/94

**Full Changelog**: https://github.com/openbao/openbao-helm/compare/openbao-0.18.3...openbao-0.18.4

## 0.18.3

### Changes

- fix: missing namespace by @swallimann-dinum in https://github.com/openbao/openbao-helm/pull/93

**Full Changelog**: https://github.com/openbao/openbao-helm/compare/openbao-0.18.2...openbao-0.18.3

## 0.18.2

### Changes

- feat(server): add configurable podManagementPolicy parameter by @azalio in https://github.com/openbao/openbao-helm/pull/90

**Full Changelog**: https://github.com/openbao/openbao-helm/compare/openbao-0.18.1...openbao-0.18.2

## 0.18.1

### Changes

- Add OCM artifact for OpenBao by @voigt in https://github.com/openbao/openbao-helm/pull/75
- chore(openbao): upgrade to 2.4.1 by @pree in https://github.com/openbao/openbao-helm/pull/87
- fix(ocm): use correct file extension for workflow by @pree in https://github.com/openbao/openbao-helm/pull/88
- fix(workflow/release): add `workflow_dispatch` to allow triggering manual releases by @pree in https://github.com/openbao/openbao-helm/pull/89
- give ocm job package write permissions by @phyrog in https://github.com/openbao/openbao-helm/pull/91

**Full Changelog**: https://github.com/openbao/openbao-helm/compare/openbao-0.18.0...openbao-0.18.1

## 0.18.0

### Changes

- chore(openbao-csi): bump to version 2.0.0 by @eyenx in https://github.com/openbao/openbao-helm/pull/86

**Full Changelog**: https://github.com/openbao/openbao-helm/compare/openbao-0.17.1...openbao-0.18.0
