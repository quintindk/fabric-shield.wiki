# Development and Contributing

How to set up, develop, and contribute to Fabric Shield.

---

## Repository Structure

```
fabric-shield/
├── .github/workflows/       # CI/CD pipelines (ci.yml, cd.yml)
├── docs/                    # Specification and wiki pages
├── infra/
│   ├── main.bicep           # Top-level Bicep template
│   ├── main.parameters.json
│   └── modules/             # Bicep modules (function-app, keyvault,
│                            #   log-analytics, log-ingestion,
│                            #   app-insights, storage)
├── policy/
│   ├── fabric-policy.schema.json   # JSON Schema for policy files
│   └── examples/                   # Sample policies (banking-baseline,
│                                   #   minimal, full-lockdown)
├── sentinel/
│   ├── analytics-rules/     # Exportable Sentinel rule definitions
│   └── workbook/            # Compliance workbook (KQL queries)
├── src/
│   ├── function_app.py      # Azure Function entry point
│   ├── host.json
│   ├── requirements.txt
│   ├── scanners/            # Scanner implementations
│   │   ├── tenant_settings.py
│   │   └── workspace_scanner.py
│   └── shared/              # Shared utilities
│       ├── auth.py
│       ├── log_ingestion.py
│       └── policy_loader.py
├── tests/                   # Unit tests with mock API responses
├── azure.yaml               # Azure Developer CLI configuration
├── pyproject.toml
├── CONTRIBUTING.md
├── LICENSE (MIT)
└── README.md
```

---

## Local Development Setup

**Prerequisites:** Python 3.11+, [Azure Functions Core Tools](https://learn.microsoft.com/azure/azure-functions/functions-run-local), Azure CLI.

```bash
git clone https://github.com/<your-username>/fabric-shield.git
cd fabric-shield
pip install -e ".[dev]"
```

---

## Dev Commands

| Task           | Command                                                       |
| -------------- | ------------------------------------------------------------- |
| Lint           | `ruff check src/ tests/`                                      |
| Format         | `ruff format src/ tests/`                                     |
| Test           | `pytest`                                                      |
| Validate Bicep | `az bicep build --file infra/main.bicep --stdout > /dev/null` |
| Run locally    | `cd src && func start`                                        |

---

## Adding New Policy Rules

1. **Add checker logic** in the appropriate scanner under `src/scanners/`
2. **Update the JSON schema** in `policy/fabric-policy.schema.json`
3. **Add an example** to the relevant policy file in `policy/examples/`
4. **Add unit tests** with mock API responses in `tests/`

See [Policy Rules Schema](Policy-Rules-Schema) for the schema structure and [Scanner Implementations](Scanner-Implementations) for how scanners work.

---

## MVP Scope (Implemented)

- Tenant settings drift detection (scan → compare → log)
- Workspace compliance scanning (guest users, labels, data sources)
- Bicep infrastructure (Deploy to Azure)
- Example policy files (banking baseline, minimal, full lockdown)
- Sentinel analytics rules (exportable)

## Future Scope (Planned)

- Policy exemptions — exclude specific workspaces/settings with justification
- Remediation actions — auto-fix via tenant settings write API
- Compliance dashboard — Power BI template
- Slack/Teams webhook notifications
- Multi-tenant support
- Policy initiatives — bundles of rules

---

## Pull Request Process

1. Fork the repo and create a feature branch: `git checkout -b feature/my-feature`
2. Ensure all tests pass and linting is clean
3. Update documentation if your change affects user-facing behavior
4. Add tests for new functionality
5. Submit a PR against `main`

## Code Style

- Python code follows [ruff](https://docs.astral.sh/ruff/) defaults
- Keep functions focused and testable
- Use type hints
- Prefer `DefaultAzureCredential` for authentication

## Reporting Issues

Use GitHub Issues for bug reports and feature requests. Include reproduction steps for bugs.

---

**Related:** [Architecture](Architecture) · [Scanner Implementations](Scanner-Implementations) · [Policy Rules Schema](Policy-Rules-Schema) · [References](References)
