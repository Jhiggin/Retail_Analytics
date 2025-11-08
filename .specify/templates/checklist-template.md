# Constitution Compliance Checklist

**Purpose**: Ensure features comply with the Retail Analytics Demo Constitution (v1.0.0)
**Use During**: Feature planning, design review, pre-PR self-review, code review

## I. Code Quality & Standards

- [ ] CHK001 Python code follows PEP 8 (100 char line length)
- [ ] CHK002 Type hints added to all function signatures
- [ ] CHK003 Google-style docstrings for all public functions/classes
- [ ] CHK004 Black formatter applied (no formatting violations)
- [ ] CHK005 Flake8 linting passes (zero violations)
- [ ] CHK006 Naming conventions followed (snake_case, PascalCase, UPPER_SNAKE_CASE)

## II. Test-Driven Development (NON-NEGOTIABLE)

- [ ] CHK007 Unit tests written BEFORE implementation
- [ ] CHK008 Tests reviewed and approved
- [ ] CHK009 Tests fail appropriately before implementation
- [ ] CHK010 Integration tests for end-to-end pipeline
- [ ] CHK011 Data quality tests for transformations
- [ ] CHK012 Code coverage ≥80% for business logic
- [ ] CHK013 Test fixtures in `tests/fixtures/` directory
- [ ] CHK014 PySpark tests use `chispa` or similar for DataFrame validation

## III. Spark Performance Optimization

- [ ] CHK015 DataFrame API used (no RDDs)
- [ ] CHK016 No `collect()` on large datasets
- [ ] CHK017 No `count()` for existence checks
- [ ] CHK018 Unnecessary shuffles minimized
- [ ] CHK019 UDFs avoided (or justified if absolutely necessary)
- [ ] CHK020 Data partitioned appropriately (documented)
- [ ] CHK021 Caching strategy documented (if used)
- [ ] CHK022 Small tables broadcasted in joins (<100MB)
- [ ] CHK023 Delta Lake used for data storage
- [ ] CHK024 Filters applied early (predicate pushdown)
- [ ] CHK025 Partitioning decision documented in `decisions/` (if significant)

## IV. Design Documentation (NON-NEGOTIABLE)

**Architecture Decision Records**:
- [ ] CHK026 Technology choice decisions documented
- [ ] CHK027 Data architecture patterns documented
- [ ] CHK028 Performance trade-offs documented
- [ ] CHK029 Integration patterns documented
- [ ] CHK030 Security implementations documented
- [ ] CHK031 ADRs in `decisions/` directory with proper format
- [ ] CHK032 ADRs include: Context, Decision, Consequences, Alternatives

**Pipeline Documentation**:
- [ ] CHK033 Pipeline README.md exists
- [ ] CHK034 Purpose and business value documented
- [ ] CHK035 Data sources and targets documented
- [ ] CHK036 Transformation logic summary provided
- [ ] CHK037 Schedule and dependencies documented
- [ ] CHK038 Monitoring and alerting setup documented

## V. Data Quality & Validation

**Schema Management**:
- [ ] CHK039 Explicit schemas defined (no schema inference in production)
- [ ] CHK040 Delta Lake schema enforcement enabled
- [ ] CHK041 Schema versions documented
- [ ] CHK042 Breaking changes documented

**Validation Rules**:
- [ ] CHK043 NULL constraints on required fields
- [ ] CHK044 Data type validation
- [ ] CHK045 Range checks (dates, numeric bounds)
- [ ] CHK046 Referential integrity checks (if applicable)
- [ ] CHK047 Business rule validation

**Validation by Layer**:
- [ ] CHK048 Bronze: Basic format and schema validation
- [ ] CHK049 Silver: Business rule validation and data quality checks
- [ ] CHK050 Gold: Aggregation validation and metric verification

**Quality Metrics**:
- [ ] CHK051 Record counts at each stage
- [ ] CHK052 NULL percentages for key fields
- [ ] CHK053 Duplicate detection rates (if applicable)
- [ ] CHK054 Schema drift detection

**Failure Handling**:
- [ ] CHK055 Invalid records logged to quarantine tables
- [ ] CHK056 Critical failures cause pipeline to fail-fast
- [ ] CHK057 Non-critical issues generate warnings with monitoring alerts

## VI. Observability & Monitoring

**Structured Logging**:
- [ ] CHK058 Python `logging` module used with JSON formatter
- [ ] CHK059 Appropriate log levels used (DEBUG, INFO, WARNING, ERROR)
- [ ] CHK060 Context included: pipeline_name, run_id, timestamp, stage, record_count

**Required Log Points**:
- [ ] CHK061 Pipeline start/end with duration
- [ ] CHK062 Data read operations logged
- [ ] CHK063 Transformation operations logged
- [ ] CHK064 Data write operations logged
- [ ] CHK065 Validation results logged
- [ ] CHK066 Errors logged with stack traces

**Metrics & Alerting**:
- [ ] CHK067 Databricks metrics instrumented
- [ ] CHK068 Execution time monitored
- [ ] CHK069 Data volume trends monitored
- [ ] CHK070 Failure rates monitored
- [ ] CHK071 Data quality scores monitored
- [ ] CHK072 Alerts configured for failures/SLA violations/data quality

**Debugging Support**:
- [ ] CHK073 Sample records logged at key stages (DEBUG mode)
- [ ] CHK074 Spark UI profiling reviewed for performance bottlenecks

## VII. Configuration Management

**Environment Support**:
- [ ] CHK075 Code supports dev, test, staging, production environments
- [ ] CHK076 Configuration externalized (not hard-coded)

**Configuration Storage**:
- [ ] CHK077 Sensitive data in Databricks Secrets
- [ ] CHK078 Runtime config via Databricks Widgets/parameters
- [ ] CHK079 Non-sensitive config in YAML/JSON under `config/`
- [ ] CHK080 Config files version controlled

**No Hard-Coding**:
- [ ] CHK081 No hard-coded database connection strings
- [ ] CHK082 No hard-coded file paths (relative or configurable)
- [ ] CHK083 No hard-coded environment-specific values
- [ ] CHK084 No hard-coded credentials or API keys

**Validation**:
- [ ] CHK085 Configuration validated at pipeline startup
- [ ] CHK086 Pipeline fails fast on missing/invalid configuration

## Azure Databricks Standards

**Development Standards**:
- [ ] CHK087 Python scripts (`.py`) used for production pipelines
- [ ] CHK088 Notebooks only for exploration/ad-hoc analysis
- [ ] CHK089 Modular design with reusable functions
- [ ] CHK090 Dependencies in `requirements.txt` with pinned versions
- [ ] CHK091 Delta Lake features leveraged (Z-ordering, auto-compaction)

**Security**:
- [ ] CHK092 Unity Catalog used for data governance (if available)
- [ ] CHK093 Row/column-level security implemented (if required)
- [ ] CHK094 Delta Lake audit logging enabled
- [ ] CHK095 Principle of least privilege followed

**Performance**:
- [ ] CHK096 Cluster sized appropriately with autoscaling
- [ ] CHK097 Photon engine enabled for supported workloads
- [ ] CHK098 Performance targets met (batch <4 hours, near-real-time <15 min, queries <30s)

## Pre-PR Final Review

- [ ] CHK099 All tests pass (unit, integration, data quality)
- [ ] CHK100 Code coverage ≥80% for new code
- [ ] CHK101 All linting/formatting checks pass
- [ ] CHK102 Documentation updated (README, docstrings, ADRs)
- [ ] CHK103 All constitution compliance checks passed

## Complexity Justification

If any principle violated due to unavoidable complexity:

- [ ] CHK104 Justification documented in `decisions/ADR-NNN-*.md`
- [ ] CHK105 Simpler approach evaluated and insufficient
- [ ] CHK106 Trade-off analysis included
- [ ] CHK107 Mitigation strategy documented
- [ ] CHK108 Technical debt tracked with remediation plan

---

**Constitution Version**: 1.0.0 | **Last Updated**: 2025-11-08

For full principle details, see `.specify/memory/constitution.md`
