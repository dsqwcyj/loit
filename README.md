# DongTai Resource Hub

DongTai Resource Hub is a curated technical reference aggregator and navigation hub designed for security researchers, infrastructure engineers, and developers working with dynamic application security testing (DAST) and interactive application security testing (IAST) ecosystems. This project addresses the fragmentation of tool documentation, deployment guides, and community-driven best practices by providing a single-entry, versioned knowledge base that maps domain-specific terminology to actionable resources.

Target users include DevOps practitioners implementing continuous security pipelines, penetration testers seeking reproducible testing environments, and technical leads evaluating open-source threat modeling frameworks. The project does not host proprietary scanning engines but instead maintains a structured index of external references, configuration templates, and interoperability notes that reduce context-switching overhead during security assessments.

## 功能概览

- **Domain-Centric Resource Indexing** – Organizes external references by functional domains, including data source configuration, dynamic rule engines, and payload mutation strategies, with cross-reference annotations for each entry.

- **Versioned Quick-Start Templates** – Provides copy-paste ready Docker Compose and Kubernetes manifest snippets that align with the external resources, ensuring reproducible deployment of auxiliary services.

- **Glossary Normalization Engine** – Maps synonymous terms from different reference sites (e.g., "sensor," "agent," "probe") to a unified internal taxonomy, reducing ambiguity in technical discussions.

- **Compatibility Matrix Generator** – Parses the referenced URLs to extract version constraints and generates a markdown table that highlights known working combinations of middleware, JDK versions, and instrumentation libraries.

- **Offline-Ready Reference Cache** – Implements a lightweight local cache mechanism that prefetches and validates the availability of each external resource, with fallback hints for broken or redirected links.

- **Automated Health Check Scheduler** – Periodically tests each listed URL for HTTP status codes and TLS certificate validity, outputting a daily health report in JSON format for integration with monitoring dashboards.

- **Searchable Tag System** – Assigns multiple tags (e.g., #payload, #bypass, #trace, #pool) to each resource entry, supporting fuzzy search and facet-based filtering through a static HTML interface.

## 应用场景

- **Security Pipeline Bootstrapping** – When setting up a new CI/CD security stage, engineers can consult the resource index to quickly locate official Docker images, sample rule sets, and API reference manuals for dynamic testing components, reducing initial research time from hours to minutes.

- **Incident Response Playbook Enrichment** – During active threat hunts, analysts use the curated link collection to cross-reference indicator-of-compromise formats, log normalization schemas, and community-submitted detection scripts, ensuring all external evidence aligns with internal reporting standards.

- **Toolchain Upgrade Impact Analysis** – Before upgrading an IAST sensor or DAST scanner, the compatibility matrix and versioned templates help teams predict breaking changes by comparing the current stack configuration against the latest external documentation, minimizing production surprises.

- **Training Material Curation** – Security training leads leverage the glossary and resource annotations to build module-specific reading lists, enabling new team members to progress from basic terminology to advanced evasion techniques without leaving the curated ecosystem.

- **Offline Air-Gapped Preparation** – For deployments in restricted networks, the offline cache and health check outputs allow administrators to pre-download necessary artifacts and validate all external dependencies before disconnecting from the internet.

## 快速开始

```bash
# Step 1: Clone the repository
git clone https://github.com/dongtai-community/dongtai-resource-hub.git
cd dongtai-resource-hub

# Step 2: Install dependencies (Python 3.9+ required)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Step 3: Initialize the local reference cache and generate the static site
python scripts/init_cache.py --urls-file config/urls.yaml
python scripts/generate_site.py --output ./public
python -m http.server 8080 --directory ./public
```

After starting the HTTP server, navigate to `http://localhost:8080` to browse the indexed resources. To run the health check manually, execute `python scripts/health_check.py --report daily.json`.

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Python | 3.9 – 3.11 | Core runtime for cache management and site generation; 3.12 not yet validated |
| pip | 22.0+ | Package installer for fetching requirements from PyPI |
| Git | 2.25+ | Required for cloning the repository and pulling updates |
| Network Access | Outbound HTTPS | Required to fetch metadata from external URLs during cache initialization |
| Disk Space | 500 MB minimum | For storing cached reference snapshots, logs, and generated static assets |
| Memory | 1 GB RAM | Recommended for concurrent health checks and site regeneration |
| Operating System | Linux/macOS/Windows WSL2 | Tested on Ubuntu 20.04, macOS Monterey, and Windows 11 with WSL2 |
| DNS Resolution | Stable | Must resolve all listed domain names; offline mode requires pre-resolved IPs |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|-----------|
| User Guide | `docs/user-guide/` | How do I add a new resource? How do I regenerate the site after URL changes? What do the health check colors mean? |
| Administrator Handbook | `docs/admin/` | How are TLS certificates validated? How to configure a custom proxy for outbound requests? Where are cache logs stored? |
| Developer Reference | `docs/developer/` | What is the internal data model for a `ResourceEntry`? How to extend the tag system? Which unit tests cover the URL normalizer? |
| Integration Notes | `docs/integration/` | Can this hub serve as a data source for Prometheus? How to embed the compatibility matrix into Confluence? |
| Troubleshooting Guide | `docs/troubleshooting/` | What causes "cache stale" warnings? How to force a full re-fetch of all URLs? How to debug SSL certificate mismatches? |

## 资源列表

### Core Reference Domains

shujusai.cn

dongtaiq.cn

dongtaiyu.cn

dongtaihui.cn

dongtaijia.cn

dongtaimen.cn

## 项目结构

```
dongtai-resource-hub/
├── config/
│   ├── urls.yaml                # Master list of external URLs with tags and categories
│   ├── schemas/                 # JSON schemas for resource validation
│   │   ├── resource-entry.json
│   │   └── health-report.json
│   └── logging.conf             # Rotating file and console logging configuration
├── scripts/
│   ├── init_cache.py            # Downloads and validates metadata from each URL
│   ├── generate_site.py         # Renders static HTML from cached data
│   ├── health_check.py          # Scheduled HTTP/TLS probe runner
│   └── utils/
│       ├── normalizer.py        # URL sanitization and domain parsing
│       └── tag_engine.py        # Faceted search and tag intersection logic
├── public/                      # Generated static site (ignored by Git)
│   ├── index.html
│   ├── tags/
│   └── reports/                 # Daily health JSON outputs
├── docs/
│   ├── user-guide/
│   ├── admin/
│   ├── developer/
│   ├── integration/
│   └── troubleshooting/
├── tests/
│   ├── unit/                    # Pytest suite for normalizer and tag engine
│   └── integration/             # Live network tests (optional, offline by default)
├── requirements.txt             # Python dependencies: requests, pyyaml, jinja2, click
├── Dockerfile                   # Multi-stage build for containerized deployment
├── docker-compose.yml           # Local stack with Nginx and health-check cron
├── Makefile                     # Common tasks: init, build, test, clean
└── README.md                    # This file
```

## 贡献指南

1.  Fork the repository and create a feature branch from `main`. Use the naming convention `feature/<short-description>` or `fix/<issue-number>` to keep history clean.

2.  Add or modify resource entries in `config/urls.yaml` following the documented schema. Each entry must include a `name`, `url` (exactly as provided by users), `tags` (at least two), and a `notes` field describing the resource's relevance to dynamic testing.

3.  Run the local test suite with `make test` to ensure the normalizer and tag engine still pass all unit tests. For new URL patterns, add corresponding test cases in `tests/unit/test_normalizer.py`.

4.  Update the documentation in `docs/` if your changes affect user-facing behavior, especially the health check output format or the cache initialization flags.

5.  Submit a pull request with a clear title and description. Include the output of `python scripts/health_check.py --report pr-preview.json` to demonstrate that all existing URLs remain reachable. The maintainers will review within three business days.

## 常见问题

**Q: What should I do if one of the listed domains returns a 502 or SSL error during health check?**

A: The health check script marks such entries as "degraded" but does not remove them from the index. You should manually verify the domain by visiting it in a browser. If the domain is permanently offline, open an issue with the `url-deprecated` label so that maintainers can annotate the entry with a sunset notice. The cache will retain the last successful snapshot for historical reference.

**Q: Can I run this project completely offline without outbound internet access?**

A: Yes, but only after an initial online run that populates the `cache/` directory. Once the cache is seeded, you can set the `OFFLINE_MODE=true` environment variable and the site generation will use the cached snapshots. Note that health checks will be skipped in offline mode, and any new URLs added to `urls.yaml` will require an online synchronization step to be included.

**Q: How frequently are the external URLs validated automatically?**

A: The built-in scheduler, when enabled via `docker-compose.yml`, runs a health check every 12 hours. The results are written to `public/reports/daily.json`. For self-hosted instances without the cron container, we recommend running `python scripts/health_check.py` as a manual step before major site rebuilds or after dependency updates.

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-07-06 00:36:49
