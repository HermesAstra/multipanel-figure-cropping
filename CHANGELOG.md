# Changelog

All notable changes to `multipanel-figure-cropping` are documented here.
This project follows [Semantic Versioning](https://semver.org/).

## [v0.1.1] - 2026-12-19

### Changed

- Clarified the installation guide: install only `SKILL.md`, `scripts/`, `examples/`, and
  `LICENSE`; keep `.git/`, `.github/`, `README.md`, `CHANGELOG.md`, and Git metadata out of
  the skills folder.

## [v0.1.0] - 2026-12-19

### Added

- Initial public release of the panel-cropping pipeline: panel-region measurement,
  colour-preserving crops, union crops, edge cleanup, and crop auditing.
- `scripts/panelkit.py` plus the `layout_probe.py`, `crop_panels.py`,
  `auto_edge_cleanup.py`, and `audit_crops.py` command-line tools.
- Two measured examples: the Nature Communications 17:6975 plate set and the staggered
  Nature 2025 (`41586_2025_9573`) plate set.
- Repository documentation and metadata: `README.md`, MIT `LICENSE`, `.gitignore`, and
  `.gitattributes`.
- GitHub Actions release workflow: pushing a `v*` tag creates a GitHub Release whose body
  is read from the matching section of this changelog.

### Notes

- Requires Python 3.8+, `numpy`, and `Pillow`; no scipy, OpenCV, or scikit-image.
- The audit reports edge ink but cannot decide whether a crop cut its own label; visual
  inspection of every crop remains mandatory.
