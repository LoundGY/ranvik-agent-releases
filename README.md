# Ranvik Agent releases

Signed installers and update manifests for Ranvik Agent. This repository contains
release metadata and compiled application packages only; application source stays
in its private repository.

The agent uses its own pinned signing key and this dedicated channel. It does not
consume updates for the older Ranvik web wrapper. Packages are immutable by version;
the update manifest is published only after package/signature verification.

Initial releases are testing builds. Apple Developer ID notarization and Windows
publisher certificate status are stated in each release; updater signature verification
is a separate protection and does not imply platform notarization.
