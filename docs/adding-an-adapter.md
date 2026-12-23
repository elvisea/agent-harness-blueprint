# Adding an adapter

## 1. Define the target

Document the target agent, supported versions, native instruction mechanisms, workflow entry points, hook support, and execution model. Link to official documentation where possible.

## 2. Implement the manifest

Create an adapter manifest conforming to [adapter.schema.json](../core/contracts/adapter.schema.json). Mark only verified capabilities as supported.

## 3. Map core concepts

For each supported capability, explain how the adapter maps:

- core rules to native project instructions;
- workflows to commands, skills, or other invocation mechanisms;
- gates to deterministic scripts or CI;
- configuration to the target environment.

## 4. Preserve the source of truth

Prefer references or generated files over manually maintained copies. If native formats require duplication, provide a reproducible generation process and a clear generated-file marker.

## 5. Validate

At minimum:

- validate the manifest against the schema;
- verify referenced core paths exist;
- inspect generated artifacts for accidental policy drift;
- run adapter-specific smoke tests in a disposable sample repository;
- document any capability that could not be tested.

## 6. Update documentation

Add the adapter to the compatibility matrix and include setup instructions, version assumptions, known limitations, and security considerations.

## Review checklist

- [ ] Adapter does not redefine shared policy.
- [ ] Capabilities are evidence-based.
- [ ] Unsupported features are explicit.
- [ ] Generated files are traceable and reproducible.
- [ ] No elevated permissions are enabled implicitly.
- [ ] Compatibility information is documented.
