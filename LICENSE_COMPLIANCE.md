# License Compliance

This document describes the license compliance implementation for the Stellar MicroPay project.

## Overview

The Stellar MicroPay project is licensed under the MIT License. To ensure compatibility, we have implemented automated license compliance checks that run as part of our CI/CD pipeline.

## Implementation

### Rust Dependencies (Contracts)

- **Tool**: `cargo-deny`
- **Configuration**: `deny.toml` in the project root
- **Allowed Licenses**: MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, Unicode-DFS-2016, CC0-1.0, 0BSD, Unlicense
- **Denied Licenses**: GPL-2.0, GPL-3.0, AGPL-1.0, AGPL-3.0, LGPL-2.0, LGPL-2.1, LGPL-3.0, EUPL-1.1, EUPL-1.2, CDDL-1.0, EPL-1.0, EPL-2.0, MPL-2.0, OSL-3.0, SSPL-1.0

### JavaScript/TypeScript Dependencies

- **Tool**: `license-checker` npm package
- **Scope**: Frontend (Next.js), Backend (Express), ZK Proof SDK (TypeScript)
- **Allowed Licenses**: MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, CC0-1.0, Unlicense, 0BSD
- **Behavior**: CI fails if any dependency uses GPL, AGPL, or other copyleft licenses incompatible with MIT

## CI Integration

License compliance checks are integrated into the existing GitHub Actions workflow (`.github/workflows/ci.yml`):

1. **Frontend job**: Runs `license-checker` after build
2. **Backend job**: Runs `license-checker` after lint
3. **ZK SDK job**: Runs `license-checker` after build
4. **Contracts job**: Runs `cargo deny check licenses` after WASM build

## Running Locally

### Rust (Contracts)

```bash
# Install cargo-deny
cargo install cargo-deny

# Run license check from project root
cargo deny check licenses
```

### JavaScript/TypeScript

```bash
# Install license-checker globally
npm install -g license-checker

# Check frontend dependencies
cd frontend
license-checker --onlyAllow 'MIT;Apache-2.0;BSD-2-Clause;BSD-3-Clause;ISC;CC0-1.0;Unlicense;0BSD' --summary

# Check backend dependencies  
cd backend
license-checker --onlyAllow 'MIT;Apache-2.0;BSD-2-Clause;BSD-3-Clause;ISC;CC0-1.0;Unlicense;0BSD' --summary

# Check ZK SDK dependencies
license-checker --onlyAllow 'MIT;Apache-2.0;BSD-2-Clause;BSD-3-Clause;ISC;CC0-1.0;Unlicense;0BSD' --summary
```

## Troubleshooting

### Adding New Dependencies

When adding new dependencies:

1. **Check the license** of the dependency before adding
2. **Ensure compatibility** with MIT license
3. **Update configuration** if needed (rare)
4. **Run compliance checks** locally before pushing

### License Exceptions

If you need to add an exception for a specific dependency:

1. **For Rust**: Add to the `exceptions` array in `deny.toml`
2. **For JavaScript**: Use `--excludePackages` flag in CI workflow

### Common Issues

- **False positives**: Some packages may have dual licensing - check manually
- **Missing license files**: Some packages may not specify licenses correctly
- **Transitive dependencies**: Check the full dependency tree for incompatible licenses

## Approved License Types

The following license types are approved as MIT-compatible:

- **MIT**: Same license as the project
- **Apache-2.0**: Permissive license compatible with MIT
- **BSD-2-Clause/BSD-3-Clause**: Permissive BSD licenses
- **ISC**: Permissive license similar to MIT
- **CC0-1.0**: Public domain dedication
- **0BSD**: Zero-clause BSD (public domain equivalent)
- **Unlicense**: Public domain dedication

## Denied License Types

The following license types are explicitly denied as incompatible with MIT:

- **GPL family**: GPL-2.0, GPL-3.0 (copyleft)
- **AGPL family**: AGPL-1.0, AGPL-3.0 (strong copyleft)  
- **LGPL family**: LGPL-2.0, LGPL-2.1, LGPL-3.0 (weak copyleft)
- **EUPL**: EUPL-1.1, EUPL-1.2 (copyleft)
- **Other copyleft**: CDDL-1.0, EPL-1.0, EPL-2.0, MPL-2.0, OSL-3.0, SSPL-1.0