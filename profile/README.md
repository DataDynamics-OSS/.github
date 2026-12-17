## Data Dynamics 오픈소스

**한국어** | [English](https://github.com/DataDynamics-OSS/.github/blob/main/profile/README.en.md)

[Data Dynamics](https://www.data-dynamics.io)가 데이터 플랫폼을 구축·운영하면서 만든 도구를 공개하는 곳입니다. AI Agent 개발 Framework, 메타데이터 카탈로그, 플랫폼 Client, Apache NiFi 확장과 모니터링, 데이터베이스 빌드·이중화 도구, UI 컴포넌트를 제공합니다.

### AI Agent · 카탈로그

| 저장소 | 설명 | 언어 | 최신 릴리스 |
|---|---|---|---|
| [argus-agent-forge](https://github.com/DataDynamics-OSS/argus-agent-forge) | 데이터 플랫폼용 통합 AI Agent 개발 Framework. 플랫폼마다 Exporter(Prometheus 메트릭·알림 규칙·Grafana 대시보드), Client(Java·Python SDK), MCP Server(AI 에이전트 도구)를 제공합니다. 대상 플랫폼은 Airflow, Atlas, Hive, MinIO AIStor, NiFi, Ranger, ZooKeeper 입니다. | Python · Java | [v0.7.0](https://github.com/DataDynamics-OSS/argus-agent-forge/releases/latest) |
| [argus-catalog](https://github.com/DataDynamics-OSS/argus-catalog) | 데이터·ML 모델·API·AI 에이전트를 한 곳에서 찾고, 이해하고, 관리하는 메타데이터 플랫폼. 데이터 카탈로그와 MLflow 호환 모델 레지스트리를 묶었고 폐쇄망에서도 동작합니다. | Python · TypeScript | [v1.0.2](https://github.com/DataDynamics-OSS/argus-catalog/releases/latest) |

### 플랫폼 Client

| 저장소 | 설명 | 언어 | 최신 릴리스 |
|---|---|---|---|
| [nifi-client](https://github.com/DataDynamics-OSS/nifi-client) | Apache NiFi REST API 스펙에서 생성한 Java·Python Client. NiFi 1.x(1.28.1)와 2.x(2.12.0)를 함께 관리합니다. | Java · Python | [v2.12.0](https://github.com/DataDynamics-OSS/nifi-client/releases/latest) |
| [ranger-client](https://github.com/DataDynamics-OSS/ranger-client) | 하나의 API 스펙에서 출발해 같은 계약 테스트를 통과하는 Apache Ranger Java·Python SDK. Admin REST, KMS, PDP, GDS 와 policy-as-code 를 다룹니다. | Java · Python | [v0.2.0](https://github.com/DataDynamics-OSS/ranger-client/releases/latest) |
| [atlas-client](https://github.com/DataDynamics-OSS/atlas-client) | Hadoop·Jersey 의존성 없이 JDK HttpClient 와 Jackson 만 쓰는 Apache Atlas Java Client. 타입 정의 DSL, 리니지, Kafka 훅, CLI 를 포함합니다. | Java | [v0.1.0](https://github.com/DataDynamics-OSS/atlas-client/releases/latest) |

### Apache NiFi

| 저장소 | 설명 | 언어 |
|---|---|---|
| [argus-flow](https://github.com/DataDynamics-OSS/argus-flow) | Apache NiFi 2.10 모노레포. 커스텀 NAR(Iceberg, Delta Lake, Debezium CDC, Hive, Kudu, Parquet 등), 배포 패키지(tar.gz·RPM·컨테이너 이미지), Kubernetes 오퍼레이터를 담고 있습니다. | Java |
| [nifi-monitoring](https://github.com/DataDynamics-OSS/nifi-monitoring) | Apache NiFi 2 / Cloudera CFM 4 모니터링 구성. Prometheus exporter, 알림 규칙, Alertmanager 설정, Grafana 대시보드를 제공합니다. | Python |

### 데이터베이스 · 인프라

| 저장소 | 설명 | 언어 | 최신 릴리스 |
|---|---|---|---|
| [WarehousePG](https://github.com/DataDynamics-OSS/WarehousePG) | WarehousePG(Greenplum 호환 MPP 데이터베이스)와 PXF 를 Rocky Linux 9 용 tar.gz·RPM 으로 재현 가능하게 빌드하는 도구 | Shell | [7.6.1-WHPG](https://github.com/DataDynamics-OSS/WarehousePG/releases/latest) |
| [patroni-postgresql-ha](https://github.com/DataDynamics-OSS/patroni-postgresql-ha) | Patroni, etcd, PgBouncer, HAProxy, Keepalived 로 PostgreSQL 이중화를 구성하는 Ansible Playbook | Shell | |
| [haproxy3-rpm-builder](https://github.com/DataDynamics-OSS/haproxy3-rpm-builder) | HAProxy 3 을 RHEL 8 / RHEL 9 용 RPM 으로 만드는 빌더 | Shell | [v3.4.7](https://github.com/DataDynamics-OSS/haproxy3-rpm-builder/releases/latest) |

### UI 컴포넌트 · 애플리케이션

| 저장소 | 설명 | 언어 |
|---|---|---|
| [trino-monaco-sql-editor](https://github.com/DataDynamics-OSS/trino-monaco-sql-editor) | Monaco Editor 기반 Trino SQL 편집기 React 컴포넌트. 자동 완성, 도움말, 정렬을 지원합니다. | TypeScript |
| [oracle-monaco-sql-editor](https://github.com/DataDynamics-OSS/oracle-monaco-sql-editor) | Monaco Editor 기반 Oracle SQL·PL/SQL 편집기 React 컴포넌트. 자동 완성, 시그니처 도움말, 서버 측 검증을 지원합니다. | TypeScript |
| [scatter-sharp](https://github.com/DataDynamics-OSS/scatter-sharp) | 대량의 제조 설비 센서 데이터를 위한 고성능 C#/.NET 산점도 차트. 차트 상태를 직렬화해 저장하고 그대로 복원합니다. | C# |
| [orbit-works](https://github.com/DataDynamics-OSS/orbit-works) | 영업기회, 프로젝트, 임직원, 급여, 청구, 자산을 통합 관리하는 중소 규모 조직용 멀티테넌트 협업·관리 서비스 | TypeScript · Python |

### 기여

이슈와 Pull Request 는 각 저장소에서 받습니다. Pull Request 를 열기 전에 해당 저장소의 README 와 CONTRIBUTING·SECURITY 문서(있는 경우)를 읽어 주십시오. 보안 문제는 공개 이슈가 아니라 비공개로 알려 주십시오. 라이선스는 저장소마다 다르므로 각 저장소의 LICENSE 를 확인하십시오.
