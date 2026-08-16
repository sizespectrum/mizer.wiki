# Welcome to the mizer Developer Wiki

This wiki contains technical architecture documentation and guides for developers, maintainers, and contributors to the [mizer](https://github.com/sizespectrum/mizer) R package.

For user guides, cheatsheets, and function references, visit the [mizer website](https://sizespectrum.org/mizer/).

---

## Getting Started as a Contributor

- **[Working with git and GitHub](Working-with-git-and-GitHub)**: Step-by-step tutorial on branches, commits, pull requests, and syncing with upstream.
- **[Developer FAQ](Developer-FAQ)**: Common contributor questions (branch management, clean master branch, etc.).

---

## Architecture & Developer Guides

- **[Array Wrapper Classes](Array-Wrapper-Classes)**: The `ArraySpeciesBySize` and sibling S3 wrapper classes, `Ops` arithmetic stripping, and slot assignment rules.
- **[Integrating over the Size Grid](Size-Grid-Integrals)**: First-order vs second-order quadrature schemes (`second_order_w`), `sizeIntegral()`, and avoiding double-counting traps.
- **[Species Parameter Defaults](Species-Parameter-Defaults)**: Where parameter defaults belong (setter-owned vs central), and `given_species_params` mechanics.
- **[Condition and Signal Handling](Condition-and-Signal-Handling)**: The `signal_info()` system, `info_level`, severity levels, and frozen rate warnings.
- **[Documenting S3 Generics](Documenting-S3-Generics)**: Documenting multi-method S3 generics on a shared man page without `R CMD check` codoc warnings.
- **[Upgrading Mizer Data Objects](Upgrading-Mizer-Data-Objects)**: Steps for adding slots to `MizerParams` / `MizerSim`, updating `upgradeParams()`, and bumping version gating.
- **[Test Organisation](Test-Organisation)**: Test file naming conventions (`test-<file>.R`) and snapshot rules.
- **[Test Fixtures and Keeping the Suite Fast](Test-Fixtures)**: Shared `_small` fixtures in `helper.R`, `delayedAssign()`, and parallel test execution.
- **[Building Documentation and Website](Building-Documentation-and-Website)**: Generating cheatsheets, maintaining `llms.txt`, and configuring `_pkgdown.yml`.
