# braidlab wiki

[braidlab workflow](braidlab-workflow): how the repository is structured; Git usage and tips.

Main in-repo references:

- `devel/ci-workflow.md`: CI/release runbook.
- `devel/release-config.md`: pinned values and override knobs.
- `.github/workflows/build-braidlab-packages.yml`: CI implementation.

CI here stands for "Continuous Integration", where GitHub Actions
automatically build packages for Linux, Windows, and macOS.

Other useful markdown files in the repository:

- `README.md`: project overview and usage basics.
- `CHANGELOG.md`: release history and notable changes.
- `devel/portability.md`: GMP portability notes and packaging rationale.
- `extern/README.md`: overview of bundled external dependencies.
- `extern/cbraid/README.md`: cbraid submodule notes.
- `extern/trains/README.md`: trains library notes.
