<!--
Sync Impact Report - Constitution Update
=========================================
Version Change: 0.0.0 → 1.0.0
Change Type: MAJOR - Initial constitution ratification with complete principle set

Modified/Added Principles:
- NEW: I. Code Quality & Standards - Established Python/PySpark coding standards
- NEW: II. Test-Driven Development (NON-NEGOTIABLE) - Mandatory testing discipline
- NEW: III. Spark Performance Optimization - Data engineering performance requirements
- NEW: IV. Design Documentation - Architecture decision recording mandate
- NEW: V. Data Quality & Validation - Data integrity principles
- NEW: VI. Observability & Monitoring - Logging and metrics requirements
- NEW: VII. Configuration Management - Environment-agnostic development

Added Sections:
- Azure Databricks Standards
- Development Workflow & Quality Gates

Templates Status:
- ✅ plan-template.md - Constitution Check section compatible
- ✅ spec-template.md - Requirements align with data quality principles
- ✅ tasks-template.md - Task categorization supports all principle types

Follow-up TODOs:
- None - all placeholders filled

Last Updated: 2025-11-08
-->

# Retail Analytics Demo Constitution

## Core Principles

### I. Code Quality & Standards

All code MUST adhere to Python and PySpark best practices to ensure maintainability, 
readability, and team collaboration:

- **PEP 8 Compliance**: All Python code MUST follow PEP 8 style guidelines with maximum 
  line length of 100 characters for better readability in notebooks
- **Type Hints**: Functions and methods MUST include type hints for parameters and return 
  values to improve IDE support and catch type errors early
- **Docstrings**: All public functions, classes, and modules MUST have Google-style 
  docstrings describing purpose, parameters, returns, and exceptions
- **Code Formatting**: Black formatter MUST be used for consistent code formatting; 
  Flake8 for linting
- **Naming Conventions**: 
  - Variables and functions: `snake_case`
  - Classes: `PascalCase`
  - Constants: `UPPER_SNAKE_CASE`
  - Private members: `_leading_underscore`

**Rationale**: Consistent code quality standards reduce cognitive load during code reviews, 
make onboarding faster, and prevent bugs through static analysis and clear documentation.

### II. Test-Driven Development (NON-NEGOTIABLE)

Testing is mandatory and MUST follow a disciplined approach to ensure reliability and 
prevent regressions:

- **Test-First Discipline**: For all new features:
  1. Write failing tests first (unit and integration)
  2. Get user/stakeholder approval on test scenarios
  3. Verify tests fail appropriately
  4. Implement code to make tests pass
  5. Refactor while keeping tests green
- **Coverage Requirements**: Minimum 80% code coverage for business logic; 100% for 
  critical data transformations
- **Test Types Required**:
  - **Unit Tests**: All transformation functions, business logic, utilities (pytest)
  - **Integration Tests**: End-to-end pipeline execution with sample datasets
  - **Data Quality Tests**: Schema validation, data quality checks, constraint validation
- **Test Data**: Use realistic sample datasets; maintain separate test fixtures in 
  `tests/fixtures/` directory
- **Spark Testing**: Use PySpark testing utilities (e.g., `chispa`) for DataFrame 
  comparison and validation

**Rationale**: TDD catches bugs early, provides living documentation, enables confident 
refactoring, and ensures data pipelines produce correct results consistently.

### III. Spark Performance Optimization

All Spark code MUST be optimized for performance and cost efficiency following Databricks 
best practices:

- **DataFrame API**: MUST use DataFrame/Dataset API over RDDs; SQL operations preferred 
  where readable
- **Avoid Anti-Patterns**:
  - NO `collect()` on large datasets
  - NO `count()` for existence checks (use `isEmpty()` or `limit(1)`)
  - NO excessive shuffles (minimize joins, repartitions, and wide transformations)
  - NO UDFs unless absolutely necessary (use built-in functions or Pandas UDFs)
- **Partitioning Strategy**:
  - Write data partitioned by frequently-queried columns (e.g., date, category)
  - Right-size partitions (128MB-1GB per partition ideal)
  - Document partitioning decisions in `decisions/` folder
- **Caching Strategy**: Cache intermediate DataFrames only when reused multiple times; 
  unpersist when done
- **Broadcasting**: Use `broadcast()` for small lookup tables in joins (<100MB)
- **File Formats**: Use Delta Lake for all data storage; Parquet only for external 
  integration requirements
- **Predicate Pushdown**: Apply filters as early as possible in transformation chain

**Rationale**: Proper Spark optimization reduces processing time by 10-100x, lowers cloud 
costs significantly, and ensures scalability as data volumes grow.

### IV. Design Documentation (NON-NEGOTIABLE)

All significant architectural and technical decisions MUST be documented to maintain 
institutional knowledge:

- **Architecture Decision Records (ADRs)**: MUST create ADR for:
  - Technology choices (e.g., Delta vs Parquet, streaming vs batch)
  - Data architecture patterns (e.g., medallion architecture, data modeling approaches)
  - Performance trade-offs (e.g., caching strategy, partition sizing)
  - Integration patterns (e.g., API design, data source connections)
  - Security implementations (e.g., access control, encryption approaches)
- **ADR Location**: All ADRs MUST be stored in `decisions/` directory at repository root
- **ADR Format**: Use markdown with structure:
  ```
  # ADR-NNN: [Decision Title]
  
  **Date**: YYYY-MM-DD
  **Status**: Proposed | Accepted | Deprecated | Superseded by ADR-XXX
  **Context**: What is the issue/situation motivating this decision?
  **Decision**: What decision was made and why?
  **Consequences**: What are the positive and negative outcomes?
  **Alternatives Considered**: What other options were evaluated?
  ```
- **Pipeline Documentation**: Each pipeline MUST have a README.md describing:
  - Purpose and business value
  - Data sources and targets
  - Transformation logic summary
  - Schedule and dependencies
  - Monitoring and alerting setup

**Rationale**: Documentation prevents knowledge loss during team changes, accelerates 
troubleshooting, and provides context for future refactoring decisions.

### V. Data Quality & Validation

Data integrity MUST be validated at every stage to ensure reliable analytics and reporting:

- **Schema Enforcement**: 
  - Use Delta Lake schema enforcement and evolution
  - Define explicit schemas for all data ingestion (no schema inference in production)
  - Version schemas and document breaking changes
- **Data Validation Rules**: MUST implement checks for:
  - NULL constraints on required fields
  - Data type validation
  - Range checks (e.g., dates, numeric bounds)
  - Referential integrity for foreign keys
  - Business rule validation (e.g., revenue > 0, valid status codes)
- **Validation Placement**:
  - **Bronze Layer**: Basic format and schema validation
  - **Silver Layer**: Business rule validation and data quality checks
  - **Gold Layer**: Aggregation validation and metric verification
- **Quality Metrics**: Track and monitor data quality metrics:
  - Record counts at each stage
  - NULL percentages for key fields
  - Duplicate detection rates
  - Schema drift detection
- **Failure Handling**: 
  - Invalid records MUST be logged to quarantine tables with error details
  - Pipeline MUST fail-fast on critical validation failures
  - Warnings for non-critical issues with monitoring alerts

**Rationale**: Data quality issues compound through pipelines; early detection prevents 
incorrect analytics, saves debugging time, and maintains stakeholder trust.

### VI. Observability & Monitoring

All pipelines MUST be instrumented for monitoring, debugging, and operational visibility:

- **Structured Logging**:
  - Use Python `logging` module with JSON formatters for structured logs
  - Log levels: DEBUG (development), INFO (key milestones), WARNING (recoverable issues), 
    ERROR (failures)
  - Include context: pipeline_name, run_id, timestamp, stage, record_count
- **Required Log Points**:
  - Pipeline start/end with duration
  - Data read operations (source, record count, filters applied)
  - Transformations (operation, input/output counts, duration)
  - Data write operations (target, partition info, records written)
  - Validation results (rules checked, pass/fail counts)
  - Error details with stack traces
- **Metrics & Alerting**:
  - Instrument pipelines with Databricks metrics
  - Monitor: execution time, data volume trends, failure rates, data quality scores
  - Set alerts for: pipeline failures, SLA violations, data quality degradation, 
    unexpected data volume changes
- **Performance Profiling**: Use Spark UI and Databricks performance tools to identify 
  bottlenecks
- **Debugging Support**: Log sample records (first 5) at key transformation stages in 
  DEBUG mode

**Rationale**: Good observability reduces mean-time-to-resolution (MTTR) from hours to 
minutes, enables proactive issue detection, and provides audit trails for compliance.

### VII. Configuration Management

Code MUST be environment-agnostic with externalized configuration for portability and security:

- **Environment Separation**: MUST support dev, test, staging, and production environments
- **Configuration Storage**:
  - Databricks Secrets for sensitive data (credentials, API keys, connection strings)
  - Databricks Widgets or notebook parameters for runtime configuration
  - Config files (YAML/JSON) for non-sensitive environment-specific settings
  - Store config files in repository under `config/` directory
- **No Hard-Coding**: MUST NOT hard-code:
  - Database connection strings
  - File paths (use relative paths or configurable base paths)
  - Environment-specific values (server names, account IDs)
  - Credentials or API keys (use Secrets)
- **Configuration Validation**: Validate all configuration at pipeline startup; fail-fast 
  on missing or invalid configuration
- **Infrastructure as Code**: Databricks workspace configuration MUST be managed via 
  Terraform or ARM templates (version controlled)

**Rationale**: Externalized configuration enables seamless promotion across environments, 
improves security posture, and supports disaster recovery and infrastructure replication.

## Azure Databricks Standards

### Technology Stack

- **Platform**: Azure Databricks (DBR 13.3 LTS or later recommended)
- **Language**: Python 3.10+ with PySpark 3.4+
- **Data Format**: Delta Lake (default), Parquet (external integration only)
- **Orchestration**: Azure Data Factory or Databricks Workflows
- **Version Control**: Git integration with feature branch workflow
- **Testing**: pytest, chispa (Spark testing), Great Expectations (data quality)
- **CI/CD**: Azure DevOps or GitHub Actions with Databricks Asset Bundles

### Development Standards

- **Notebook vs Scripts**: Prefer Python scripts (`.py`) over notebooks for production 
  pipelines; notebooks for exploration and ad-hoc analysis only
- **Modular Design**: Break complex pipelines into reusable functions and modules
- **Dependency Management**: Use `requirements.txt` or `pyproject.toml`; pin versions
- **Delta Lake Features**: Leverage Delta optimizations (Z-ordering, auto-compaction, 
  vacuum)
- **Security**: 
  - Use Unity Catalog for data governance
  - Implement row/column-level security where required
  - Enable Delta Lake audit logging
  - Follow principle of least privilege for access control

### Performance Guidelines

- **Cluster Sizing**: Right-size clusters for workload; use autoscaling
- **Spot Instances**: Use for non-critical development/test workloads
- **Photon Engine**: Enable for supported workloads (20-30% performance gain)
- **Performance Targets**:
  - Batch pipelines: Complete within scheduled window (typically <4 hours)
  - Near-real-time: Latency <15 minutes end-to-end
  - Query performance: P95 <30 seconds for standard analytical queries

## Development Workflow & Quality Gates

### Feature Development Process

1. **Design Phase**:
   - Create specification in `/specs/[###-feature-name]/spec.md` using template
   - Document architecture decisions in `decisions/ADR-NNN-*.md`
   - Get approval from technical lead/architect
   
2. **Implementation Phase**:
   - Create feature branch following naming convention
   - Write tests first (unit, integration, data quality)
   - Implement code to pass tests
   - Ensure all linting and formatting checks pass
   - Update documentation (README, docstrings, ADRs)
   
3. **Review Phase** (Pre-PR Checklist):
   - [ ] All tests pass (unit, integration, data quality)
   - [ ] Code coverage ≥80% for new code
   - [ ] No linting errors (Flake8 clean)
   - [ ] Code formatted with Black
   - [ ] Type hints added
   - [ ] Docstrings complete
   - [ ] Performance validated (Spark UI review for large transformations)
   - [ ] Logging instrumented at key points
   - [ ] Configuration externalized
   - [ ] ADRs created for significant decisions
   - [ ] Pipeline README updated
   
4. **Code Review Requirements**:
   - Minimum 1 approving review from team member
   - Architecture changes require architect approval
   - Performance-critical code requires performance validation
   - Reviewers MUST verify constitution compliance
   
5. **Deployment**:
   - Deploy to dev/test environment first
   - Validate with production-like data volumes
   - Get stakeholder sign-off before production deployment
   - Monitor closely for first 24 hours after production deployment

### Quality Gates (Automated CI/CD)

Pull requests MUST pass all automated gates before merge:

- **Linting**: Flake8 with project configuration (zero violations)
- **Formatting**: Black check (zero formatting issues)
- **Type Checking**: mypy validation (optional but recommended)
- **Unit Tests**: pytest suite passes with ≥80% coverage
- **Integration Tests**: Sample pipeline execution succeeds
- **Security Scan**: Dependency vulnerability check (no high/critical issues)
- **Documentation**: Docstring coverage check

## Governance

### Constitution Authority

This Constitution supersedes all other development practices and guidelines. All code, 
designs, and decisions MUST comply with these principles.

### Amendment Process

1. Propose amendment in team discussion (document in GitHub issue)
2. Document rationale and impact analysis
3. Require 2/3 team approval
4. Update constitution with version bump:
   - **MAJOR**: Backward-incompatible governance changes or principle removal
   - **MINOR**: New principles added or material expansions
   - **PATCH**: Clarifications, wording improvements, typo fixes
5. Create migration plan for existing code if needed
6. Update all related templates and documentation

### Compliance & Enforcement

- All pull requests MUST be reviewed for constitution compliance
- Use `.specify/templates/checklist-template.md` for pre-PR self-review
- Technical debt that violates principles MUST be justified in writing (ADR) and tracked 
  with remediation plan
- Annual constitution review to ensure principles remain relevant

### Complexity Justification

When complexity is unavoidable (e.g., performance optimization requires UDF), document in 
`decisions/` with:
- Why simpler approach is insufficient
- Performance/functionality trade-off analysis
- Mitigation strategy for added complexity (e.g., extensive testing, documentation)

**Version**: 1.0.0 | **Ratified**: 2025-11-08 | **Last Amended**: 2025-11-08
