## Data Dynamics Open Source

[한국어](https://github.com/DataDynamics-OSS/.github/blob/main/profile/README.md) | **English**

Tools that [Data Dynamics](https://www.data-dynamics.io) built while deploying and operating data platforms: an AI agent development framework, a metadata catalog, platform clients, Apache NiFi extensions and monitoring, database build and high-availability tooling, and UI components.

### AI agents & catalog

| Repository | Description | Language | Latest release |
|---|---|---|---|
| [argus-agent-forge](https://github.com/DataDynamics-OSS/argus-agent-forge) | Unified AI agent development framework for data platforms. Each platform gets an Exporter (Prometheus metrics, alert rules, Grafana dashboards), a Client (Java and Python SDKs), and an MCP Server (tools for AI agents). Covers Airflow, Atlas, Hive, MinIO AIStor, NiFi, Ranger, and ZooKeeper. | Python · Java | [v0.7.0](https://github.com/DataDynamics-OSS/argus-agent-forge/releases/latest) |
| [argus-catalog](https://github.com/DataDynamics-OSS/argus-catalog) | Metadata platform for finding, understanding, and managing data, ML models, APIs, and AI agents in one place. Combines a data catalog with an MLflow-compatible model registry and runs in air-gapped environments. | Python · TypeScript | [v1.0.2](https://github.com/DataDynamics-OSS/argus-catalog/releases/latest) |

### Platform clients

| Repository | Description | Language | Latest release |
|---|---|---|---|
| [nifi-client](https://github.com/DataDynamics-OSS/nifi-client) | Java and Python clients generated from the Apache NiFi REST API spec. NiFi 1.x (1.28.1) and 2.x (2.12.0) are maintained side by side. | Java · Python | [v2.12.0](https://github.com/DataDynamics-OSS/nifi-client/releases/latest) |
| [ranger-client](https://github.com/DataDynamics-OSS/ranger-client) | Apache Ranger SDK for Java and Python, built from a single API spec and passing the same contract tests. Covers Admin REST, KMS, PDP, GDS, and policy-as-code. | Java · Python | [v0.2.0](https://github.com/DataDynamics-OSS/ranger-client/releases/latest) |
| [atlas-client](https://github.com/DataDynamics-OSS/atlas-client) | Apache Atlas Java client that depends only on the JDK HttpClient and Jackson, with no Hadoop or Jersey. Includes a type definition DSL, lineage, Kafka hooks, and a CLI. | Java | [v0.1.0](https://github.com/DataDynamics-OSS/atlas-client/releases/latest) |

### Apache NiFi

| Repository | Description | Language |
|---|---|---|
| [argus-flow](https://github.com/DataDynamics-OSS/argus-flow) | Apache NiFi 2.10 monorepo: custom NARs (Iceberg, Delta Lake, Debezium CDC, Hive, Kudu, Parquet, and more), distribution packaging (tar.gz, RPM, container image), and a Kubernetes operator. | Java |
| [nifi-monitoring](https://github.com/DataDynamics-OSS/nifi-monitoring) | Monitoring setup for Apache NiFi 2 and Cloudera CFM 4: a Prometheus exporter, alert rules, Alertmanager configuration, and Grafana dashboards. | Python |

### Databases & infrastructure

| Repository | Description | Language | Latest release |
|---|---|---|---|
| [WarehousePG](https://github.com/DataDynamics-OSS/WarehousePG) | Tooling that reproducibly builds WarehousePG (a Greenplum-compatible MPP database) and PXF into tar.gz and RPM packages for Rocky Linux 9 | Shell | [7.6.1-WHPG](https://github.com/DataDynamics-OSS/WarehousePG/releases/latest) |
| [patroni-postgresql-ha](https://github.com/DataDynamics-OSS/patroni-postgresql-ha) | Ansible playbook for PostgreSQL high availability with Patroni, etcd, PgBouncer, HAProxy, and Keepalived | Shell | |
| [haproxy3-rpm-builder](https://github.com/DataDynamics-OSS/haproxy3-rpm-builder) | Builds HAProxy 3 RPM packages for RHEL 8 and RHEL 9 | Shell | [v3.4.7](https://github.com/DataDynamics-OSS/haproxy3-rpm-builder/releases/latest) |

### UI components & applications

| Repository | Description | Language |
|---|---|---|
| [trino-monaco-sql-editor](https://github.com/DataDynamics-OSS/trino-monaco-sql-editor) | Trino SQL editor React component built on the Monaco Editor, with auto-completion, built-in help, and formatting. | TypeScript |
| [oracle-monaco-sql-editor](https://github.com/DataDynamics-OSS/oracle-monaco-sql-editor) | Oracle SQL and PL/SQL editor React component built on the Monaco Editor, with auto-completion, signature help, and server-side validation. | TypeScript |
| [scatter-sharp](https://github.com/DataDynamics-OSS/scatter-sharp) | High-performance C#/.NET scatter chart for large volumes of manufacturing sensor data. Serializes the full chart state and restores it as it was. | C# |
| [orbit-works](https://github.com/DataDynamics-OSS/orbit-works) | Multi-tenant collaboration and management service for small and mid-sized organizations, covering sales opportunities, projects, employees, payroll, billing, and assets | TypeScript · Python |

### Contributing

Issues and pull requests are welcome on each repository. Before opening a pull request, please read the repository's README and its CONTRIBUTING and SECURITY files where present. Report security issues privately rather than in public issues. Licenses differ by repository, so check each repository's LICENSE.
