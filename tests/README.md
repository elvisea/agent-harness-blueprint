# Validation strategy

The blueprint currently documents intended validation; it does not yet include an automated test suite.

Future tests should cover:

- JSON Schema validation for adapter manifests;
- configuration schema validation;
- resolution of referenced core files;
- adapter capability declarations;
- generated artifact reproducibility and drift;
- smoke tests against disposable sample repositories.

Tests should avoid depending on live agent services unless explicitly marked as integration tests.
