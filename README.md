# eda-cad-builder-bench-cvdp-heavy

External data repo for [eda-cad-builder](https://github.com/ziyu4huang/eda-cad-builder):
the git bundles that CVDP's `agentic_heavy_code_generation_no_commercial` subset ships as
per-task context. Mounted as a submodule at `vendor/external/cvdp-heavy/` and read only by
`tools/make_cvdp_agentic_taskpack.sh` when regenerating or `--check`-ing the committed taskpack.
Running the tasks needs nothing from here.

- Source, scope and licences: [SOURCE.md](SOURCE.md)
- Licences: this repo claims none — see [LICENSE](LICENSE) (upstream notices: CVDP text CC BY 4.0, code Apache-2.0; each bundle under its own repo's license).
- Integrity: `shasum -a 256 -c MANIFEST.sha256` in this directory
