# Deployment Guide

This guide covers the current Python implementation of MineProt. The Web service runs on Python 3.12, FastAPI, and Uvicorn. Gemmi handles structure conversion, US-align provides structure alignment, and Foldcomp supports FCZ decompression.

Elasticsearch remains at **7.12.1**, with the bundled **IK 7.12.1** plugin.

Legacy URLs ending in `.php` are handled by Python. PHP, PHP-FPM, and MAXIT are no longer required.

## 1. Prerequisites

Use a Linux x86-64 host with Docker and Docker Compose, or Podman with a working Compose provider. The setup script checks the architecture reported by the container engine.

Before deployment, ensure that:

- Bash, the container engine, and its Compose support are installed and available to the deployment user.
- `sha256sum` is installed. `curl` is also required if the Foldcomp archive needs to be downloaded.
- Sufficient disk space and memory are available. Elasticsearch currently uses a 512 MiB JVM heap, but also consumes memory outside the heap. The Web service and alignment jobs require additional memory.
- The host can access container registries, system package repositories, and Python package repositories during the initial build. Having the base images locally does not make the entire build offline.
- The dependency archives and checksum file are available:

  ```text
  app/bin/foldcomp.tar.gz
  app/bin/usalign.tar.xz
  app/python/tools.sha256
  ```

If the Foldcomp archive is missing, setup attempts to download it and then verifies its checksum. If the US-align archive is missing, setup stops. Each archive must contain its executable, named `foldcomp` or `USalign`, at the archive root.

If checksum verification fails, check the archive source and version. Review any dependency change before updating the checksum file.

Run all setup and Compose commands from the project root.

## 2. Docker Deployment

Use a checkout containing the current Python implementation. Confirm that it includes `web/mineprot/` and `app/python/Dockerfile`; this guide does not apply to the former PHP implementation.

```bash
cd /path/to/MineProt
bash toolkit/setup.sh -c docker -p 8080 -d /absolute/path/to/mineprot-data
```

After setup completes, open `http://localhost:8080`. To access the site from another device, replace `localhost` with the server address.

The setup script:

1. Validates the arguments, engine architecture, dependency archives, and checksums.
2. Creates the data directories. If `es/` does not exist, it copies the bundled Elasticsearch initialization directory into place.
3. Updates the managed settings in the project-root `.env` file.
4. Builds the images in the foreground and starts Elasticsearch in detached mode.
5. Waits up to 180 seconds for Elasticsearch to reach yellow or green health, then starts the Web service.
6. Checks the Web `/healthz` endpoint for up to 180 seconds and exits after a successful startup.

On timeout, setup prints container status and the affected container's last 100 log lines. It leaves the containers available for diagnosis. It does not follow logs after a successful startup.

Yellow Elasticsearch health is accepted because replicas may remain unassigned in a single-node deployment.

### Setup Options

| Option | Description | Default |
| --- | --- | --- |
| `-c` | Container engine | `docker` |
| `-p` | Host Web port, from 1 to 65535 | `80` |
| `-d` | Data root containing `repo/` and `es/` | `./data` |
| `-s` | Web shared-memory cache size in MiB; `0` uses `/tmp` | `0` |
| `-h` | Show usage information | — |

Settings take precedence in this order: explicit command-line options, supported settings in the existing `.env` file, then defaults. On subsequent runs, omitted options retain the port, data directory, engine, and shared-memory settings stored in `.env`.

The data directory path must not contain single quotes or newlines.

The Web container runs with the UID and GID of the user invoking setup. Existing repository files must be readable and, for imports, writable by that user. Setup does not recursively change existing file ownership. Elasticsearch retains its image user and requires appropriate permissions on its own data directory.

## 3. Podman Deployment

Install Podman and a working Compose provider, such as `podman-compose`. Verify that the current user can run the engine and provider:

```bash
podman info
podman compose version
```

If using the standalone provider, check it with `podman-compose --version`. Setup first tries the engine's `compose` subcommand, then looks for `podman-compose`.

```bash
bash toolkit/setup.sh -c podman -p 8080 -d /absolute/path/to/mineprot-data
```

For rootless Podman, start with an unprivileged port such as 8080. Use the same user and engine connection for subsequent maintenance. Docker, rootful Podman, and rootless Podman have separate image and container stores.

Setup builds images directly with Podman. It checks the current store for local base images and uses `--pull=never` when one is available; otherwise, it downloads the missing base image. Builds use the Docker image format to preserve HEALTHCHECK instructions.

The project does not require disabling SELinux or forcing the CNI network backend. On SELinux-enabled hosts, investigate mount access denials and configure suitable labels or policies. The current Compose mounts do not include `:z` or `:Z`, so host-specific adjustments may be necessary.

## 4. Data and Cache Storage

The data root has the following structure:

```text
mineprot-data/
├── repo/    # Persistent protein repository files
└── es/      # Persistent Elasticsearch 7.12.1 node data
```

Pass the parent directory to `-d`, rather than the `repo/` directory itself. Inside the Web container, repository files are mounted at `/var/www/data`.

The current Compose configuration does not publish Elasticsearch port 9200 to the host. The Web service connects to `http://elasticsearch:9200` over the container network.

By default, Browse caches and Salign task files are stored at `/tmp/mineprot` inside the Web container. This directory is not mounted on the host and is lost when the container is recreated. Download any results that need to be retained.

### Shared-Memory Cache

To use a 1024 MiB shared-memory cache:

```bash
bash toolkit/setup.sh -c docker -p 8080 -d /absolute/path/to/mineprot-data -s 1024
```

This sets the Web container's `/dev/shm` limit to 1024 MiB and the cache path to `/dev/shm/mineprot`. To return to the default temporary filesystem cache:

```bash
bash toolkit/setup.sh -s 0
```

Setup checks the local host's `/dev/shm` total and available capacity, available memory, and cgroup memory limits. The shared-memory size is a filesystem ceiling, not reserved memory. Runtime memory pressure or a full cache can still cause failures. Shared-memory contents are lost when the container stops. These checks assume a local container engine.

### Browse Cache Behavior

Browse displays 1000 proteins per page. Cache generation retrieves Elasticsearch metadata through `_mget` in batches of 500 documents and caches both name and pLDDT sort orders.

Application API writes invalidate the relevant Browse cache. Changes made directly to existing files or Elasticsearch documents are normally reflected within five minutes, or immediately after using the page's Refresh control.

## 5. Configuration

Setup manages the following settings in the project-root `.env` file:

```text
MP_PORT
MP_DATA
MP_CE
MP_UID
MP_GID
MP_CACHE_SHM_MB
MP_CACHE_PATH
MP_SHM_SIZE_MB
```

Running setup again updates these settings according to the selected options and invoking user, while preserving other custom entries.

| Application Setting | Default | Current Compose Behavior |
| --- | --- | --- |
| `MP_REPO_PATH` | Project data directory | Set to `/var/www/data` |
| `MP_ELASTICSEARCH` | `http://elasticsearch:9200` | Set to this internal address |
| `MP_CACHE_PATH` | `/tmp/mineprot` | Read from `.env`; managed by setup |
| `MP_SALIGN_CONCURRENCY` | `2` | Configurable through `.env` |
| `MP_SALIGN_TIMEOUT` | `300` seconds per US-align invocation | Configurable through `.env` |
| `MP_MAX_BODY_BYTES` | `104857600` bytes, or 100 MiB | Fixed to this value in Compose; also limits decompressed import JSON |
| `MP_USALIGN` | `USalign` | Supported by the application; not explicitly passed by Compose |
| `MP_FOLDCOMP` | `foldcomp` | Supported by the application; not explicitly passed by Compose |

Adding a variable to `.env` does not automatically pass it into the container. To override a fixed value or provide an additional application variable, update the Compose configuration as well.

Choose alignment concurrency and timeout settings according to available CPU, memory, and workload size.