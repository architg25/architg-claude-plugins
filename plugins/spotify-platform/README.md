# spotify-platform

Spotify platform engineering skills covering the Spotify tech stack. For Spotify engineers only.

## What's Included

13 skills covering Apollo, Backstage, Kubernetes, ML serving, experimentation, data infrastructure, and more.

## Install

```
/plugin install spotify-platform@architg-plugins
```

## Skills

| Skill | Description |
|-------|-------------|
| `apollo-configuration` | HOCON/.conf patterns for Apollo framework services (gRPC, HTTP, Hermes, DB, secrets) |
| `backstage-techdocs` | Read Backstage techdocs by URL via Code Search MCP |
| `data-endpoints` | View data records, check partitions/SLOs, validate PII (AVRO, Parquet, TFRecords) |
| `decibel` | Key-value SDK patterns for Cloud Bigtable (schema, Apollo/Scio integration, Padlock) |
| `experimentation-patterns` | A/B testing: experiment setup, rollouts, sample size, metrics, targeting |
| `exposure-filtering` | Experiment exposure filtering: ExposerLib, custom sources, SRM prevention |
| `java-ml-serving-patterns` | Salem (model serving) and Fonzie (feature fetching) from Java services |
| `kubernetes-deployments` | K8s patterns: Deployment, Service, HPA, PDB, ConfigMap, Runtime CRD, Kustomize |
| `locus-caching` | Managed Memcached caching: K8s setup, Java client, multilevel (Caffeine + Locus) |
| `ml-model-patterns` | ML model architecture, training, evaluation, and production patterns |
| `mma-templates` | Grafana dashboards and alerts: bundle selection, panels, alerts, service levels |
| `moshpit` | Load testing: HTTP/gRPC config, data sources, troubleshooting |
| `rcs-patterns` | Remote config: property types, Java/mobile SDKs, resolution, testing |

## Prerequisites

### data-endpoints (for script-based features)

```bash
brew tap spotify/sptaps git@ghe.spotify.net:shared/homebrew-spotify.git
brew install hades-cli
brew tap spotify/public
brew install gcs-avro-tools gcs-parquet-cli tfreader
gcloud auth application-default login
```

Java 17 required for avro-tools and parquet-cli:
```bash
source ~/.sdkman/bin/sdkman-init.sh && sdk use java 17.0.12-amzn
```
