# DruML Builds

Public distribution repository for [DruML](https://druml.ai) — an AI-driven USB MIDI instrument training system.

This repository publishes the signed firmware builds that DruML devices in the field update to.

Nothing here is the DruML application source; this is the public delivery channel for firmware that needs to reach hardware.

---

## Fleet firmware

Every fleet release is published under [Releases](https://github.com/s0up/druml-builds/releases). Each release contains the signed firmware image for the current generation of DruML hardware, along with release notes describing what changed in detection, training behavior, and playability.

- **Latest stable** — the release marked `Latest`. This is what devices receive by default.
- **Pre-releases** — early builds published for testing ahead of a general rollout.

Devices update themselves; there is normally no reason to download an image by hand. Release notes are the best place to see what a given version changed.

Versions follow `vMAJOR.MINOR.PATCH.BUILD`, where the build number is a monotonically increasing counter across the whole fleet history.

---

## Links

- **Website** — [druml.ai](https://druml.ai)
- **Releases** — [github.com/s0up/druml-builds/releases](https://github.com/s0up/druml-builds/releases)
