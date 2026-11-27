# Maintaining this repo

`update.json` tells installed copies of the plugin which version is the latest,
what changed, and where buyers download it (their Gumroad library). It is
updated by `bin/announce.sh` in the private plugin repo.

Edit the links (`product_url`, `docs_url`, `support_url`) here by hand whenever
they change; installed sites pick them up within 12 hours. `README.md` is the
public support guide linked from the plugin.
