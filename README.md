# KO (KubeO) CLI Tool

Kubeo `ko` is the CLI used to setup Kubeo infrastructure.

## Tool chain

| Tool | Version | Purpose |
|------|---------|---------|
| Helm | 3.x+ | Package manager for Kubernetes applications |
| OpenShift | 4.x+ | Enterprise Kubernetes platform |
| Kubectl | 1.20+ | Kubernetes command-line tool |
| Git | 2.x+ | Version control system for source code management |
| AWS CLI | 2.x+ | Command-line interface for Amazon Web Services |
| Azure CLI | 2.x+ | Command-line interface for Microsoft Azure |
| Google Cloud CLI | 400.0+ | Command-line interface for Google Cloud Platform |

## Project infrastructure

* Project Collection
  * Project
    * Service

### Folder structure

```
my-collection/                    # Project Collection (root)
├── .kubeo/                       # Kubeo's configuration folder
│   ├── .project                  # Project configuration file
├── projectA/                     # Project A
│   ├── .kubeo/  
│   │   ├── .project
│   ├── src/                      # Project A source code
│   │   ├── [...]
└── projectB/                     # Project B (Multi-service monorepo)
│   ├── api-service/              # Service api
│   │   ├── .kubeo/  
│   │   │   ├── .project
│   │   ├── src/
│   │   │   ├── [...]
│   └── web-frontend/             # Service front-end
│   │   ├── .kubeo/  
│   │   │   ├── .project
│   │   ├── src/
│   │   │   ├── [...]
└── gitops/                     # External Deployments managed by GitOps operator
│   ├── redis/                  # Redis's Helm release
│   │   ├── release.yml
│   │   ├── values.yml
│   ├── kafka/                  # Kafka's Helm release
│   │   ├── release.yml
│   │   ├── values.yml
```

### Object annotations

| Annotation | Description | Example Value |
|------------|-------------|---------------|
| **kubeo.io/project** | Project identifier within the collection | `my-project` |
| **kubeo.io/service** | Service name within the project | `api-gateway` |
| **kubeo.io/version** | Version of the kubeo configuration | `v1.0.0` |
| **kubeo.io/environment** | Target environment | `production` |
| **kubeo.io/shard** | Service shard id | `br01` |

## Operation

### KO install

Bash compatible installation (Linux, macOS, Windows)

```bash
curl https://raw.githubusercontent.com/kubeo-io/ko/main/install.sh | bash
```

You can also browse and copy executable binaries from [Github repository](http://#).

### Initial setup

Display cli usage.

```bash
ko --help
```

Update `ko` tool to latest.

```bash
ko tool update
```

Verify tool requirements.

```bash
ko tool check
```

Install all required dependencies.

```bash
ko tool install-all
```

### Project inicialization

```bash
cd path/to/project/root
ko project init --name my-project
```

### Service initialization (single repo)

Services are aligned to the git repository.

```bash
# Service is a git repositoriy
cd path/to/project/root/frontend
ko service init --name my-service
```

### Service initialization (mono repo)

Services are aligned to the git repository.

```bash
# Service is a git repositoriy
cd path/to/project/root/repo
ko service init --name service-a --path service-a
ko service init --name service-b --path service-b
```

### Service build

You can build directly from project root.

```bash
# Go to project root
cd path/to/project/root
ko service build my-service #or --name my-service
```

You can build directly from service folder.

```bash
# Go to service folder
cd path/to/project/root/frontend
ko service build
```

Kubeo automatically manage Docker build for you. `ko service build` is equivalent to:

```bash
docker build /path/to/service \
  -f /path.to/service/Dockerfile \
  -t myproject/my-service:latest \
  --build-arg BUILD_VERSION=${SEMVER_LATEST} \
  --build-arg BUILD_DATE=${today()} \
  --build-arg BUILD_TIMESTAMP=${now()} \
  --build-arg BUILD_SOURCE="local"`
```

### Service deployment

Deploy to specific environment.

```bash
cd path/to/project/root/frontend
ko service release dev #dev is environment name can ben specified using --environment dev
```

