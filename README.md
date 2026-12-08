# question-papers-vault

## Moodle category exports

The Moodle XML category exports are maintained in the sibling
[`question-papers-vault-moodle`](../question-papers-vault-moodle/moodle_categories/)
repository.

## Paper selections

Optional reviewed `moodle-selection-*.yaml` files select PDFs without moving or
deleting the archive. Paths are relative to the manifest, and each SHA-256 binds
the selection to the reviewed PDF. Before use, verify the paper identities,
quality and selection, then set `reviewed: true`. Update the list and hashes
when deliberately changing the selection. Extraction usage is documented in
the sibling `academic-content-pipeline` repository.