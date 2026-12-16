# Matahari-terbit11 — project license guide

This file describes the license information identified for **this repository only**. Matahari-terbit11 is a separate project; it does not combine its code or license with other repositories.

## Main project

The root [LICENSE](LICENSE) identifies the main OpenClaw project as **MIT License**, copyright © 2026 **OpenClaw Foundation**.

Keep the original root LICENSE unchanged in copies and distributions. The MIT copyright and permission notice must accompany copies or substantial portions of the software.

## Third-party components and notices

The repository's [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) contains the detailed third-party notices and license texts currently recorded for incorporated code, implementation portions, bundled runtimes, and assets. It identifies, among others:

- Node tar archive runtime components, including Blue Oak Model License 1.0.0 and ISC notices;
- HTML entity decoding under BSD-2-Clause;
- QR-code rendering libraries under MIT;
- SQLite in macOS standalone builds as public domain;
- Pi / pi-mono portions and dependencies under MIT;
- GitHub Octicons under MIT;
- adapted Hermes Agent code under MIT;
- Beam cleaner and bundled Go runtime / included routines with their respective notices.

This list is an orientation summary, not a substitute for the detailed notices. **Keep THIRD_PARTY_NOTICES.md intact** and retain the applicable copyright notices, license texts, and attributions in source and binary distributions as required by each component's terms.

## Important handling rules

1. Do not describe all third-party components as MIT-licensed just because the main project uses MIT.
2. Do not remove or shorten required third-party copyright notices, license texts, attribution, or binary-distribution notices.
3. Before adding, replacing, or redistributing a dependency, runtime, plugin, font, image, or other asset, verify the license for the exact version included.
4. This guide summarizes the root LICENSE and the existing THIRD_PARTY_NOTICES.md. It is not a complete file-by-file or dependency-tree legal audit; dependencies and assets may carry additional terms.

This file applies only to **Matahari-terbit11**. It does not replace the root LICENSE or THIRD_PARTY_NOTICES.md.
