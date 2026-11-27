# Host Dashboard for HivePress: update info

`update.json` tells installed copies of the plugin which version is the latest,
what changed, and where buyers download it (their Gumroad library). It never
contains the plugin itself.

It is updated by `bin/announce.sh` in the (private) plugin repo. Edit the links
(`product_url`, `docs_url`, `support_url`) here by hand whenever they change;
installed sites pick them up within 12 hours.
