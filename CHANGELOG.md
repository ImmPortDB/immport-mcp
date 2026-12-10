# Changelog

## 1.4.1

- Search filters (condition, program, research focus, species, ...) and assay result filters
  ignore case. A search that returns 0 suggests the stored values that match a filter value
  in another case or contain its text (e.g. `program_name='HIPC'` → the full HIPC program names).
- Errors from the ImmPort API include its message (e.g. the allowed sort fields), so the
  request can be corrected.
- `get_assay_results`: the sex, subject-age and time filters are applied by the API.
- `get_study_files`: guidance on downloading from a hosted chat versus a local agent.
- Tool documentation matches the data: condition and program examples, sort fields, age filters.

## 1.4.0

First public release on PyPI (`uvx immport-mcp`).

- Several studies per call (up to 20, comma-separated) for `get_study_data`,
  `get_study_data_availability` and the study file manifest.
- `get_release_notes`: data releases, the notes published for a release, and each study's release history.
- `get_data_model`: tables of the ImmPort database with columns, keys, joins and indexes (no API key needed).
- Usage metrics can be turned off with `IMMPORT_METRICS_ENABLED=false`.
