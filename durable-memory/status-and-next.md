# Status and next steps

At baseline commit `2e5e11e`, all 38 tracked examples passed `lmscript --check`. The public workflow's README validator and an empty-directory render of `box-volume.lms` also passed locally.

The hosted workflow, a fresh host installation, the private implementation suite, and full gallery rendering were unverified during this documentation update. The last successful hosted run (2026-10-26) predates the move to `run_lmcode`.

- For example changes, run the affected program from an empty directory and check the generated output. Add the gallery image and caption when adding an example.
- Use [the gallery renderer](../examples/render-all.sh) when regenerating `docs/images/`.
- Update [third-party notices](../THIRD_PARTY_NOTICES.md) and [bundled license texts](../docs/third-party-licenses) together when bundled libraries change.
