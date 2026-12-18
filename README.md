# Wiremann ListenBrainz plugin

A native Wiremann plugin that submits a ListenBrainz listen after at least half
of a track has been played, up to a four-minute threshold. It stores the user
token in the operating-system credential store and sends listens from a
background worker.

This repository was created from the Wiremann native plugin template. It uses
the template's standalone release workflow and a Git dependency on
`wiremann-plugin-api`. The workflow builds against the selected stable
Wiremann release's API revision and publishes target-specific plugin archives
with ABI metadata and SHA-256 checksums. After the release assets are published,
the workflow updates `wiremann/plugin-registry/catalog.json` automatically.
This repository needs a `PLUGIN_REGISTRY_TOKEN` Actions secret: a fine-grained
personal access token with **Contents: Read and write** access to
`wiremann/plugin-registry`.

The plugin is trusted native code running in the Wiremann process; it is not
sandboxed. Configure the token in Wiremann's plugin manager using **Manage
authentication**.
