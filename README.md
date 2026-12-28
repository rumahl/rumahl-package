# rumahl-package

Standalone downloads and release publishing for the `rumahl-package` signing
CLI. The CLI source lives in [`rumahl/rumahl`](https://github.com/rumahl/rumahl/tree/main/app-packages);
this repository keeps its release assets separate from rumahl OS image releases.

## Download

Get the binary and checksums from the
[`rumahl-package-v0.1.0` release](https://github.com/rumahl/rumahl-package/releases/tag/rumahl-package-v0.1.0):

```sh
# Linux x86_64 (use rumahl-package-linux-aarch64 on ARM64)
curl --fail --location --output rumahl-package-linux-x86_64 \
  https://github.com/rumahl/rumahl-package/releases/download/rumahl-package-v0.1.0/rumahl-package-linux-x86_64
curl --fail --location --output SHA256SUMS \
  https://github.com/rumahl/rumahl-package/releases/download/rumahl-package-v0.1.0/SHA256SUMS
sha256sum --check SHA256SUMS --ignore-missing
chmod +x rumahl-package-linux-x86_64
mv rumahl-package-linux-x86_64 rumahl-package
./rumahl-package --version
```

No Rust or Node.js toolchain is needed to run the downloaded binary.

## Commands

```sh
rumahl-package keygen \
  --key-id com.example-2026-1 --publisher com.example \
  --keystore ~/keys/com.example-2026-1.json

rumahl-package register \
  --keystore ~/keys/com.example-2026-1.json \
  --publisher com.example --github alice --github-org example-org \
  --out ~/keys/publisher-registration.json

rumahl-package verify-registration --file ~/keys/publisher-registration.json

rumahl-package sign \
  --package dist/notes --manifest manifest.template.json \
  --keystore ~/keys/com.example-2026-1.json

rumahl-package verify --package dist/notes --trust-store trust.json
```

See [Publisher signing](https://rumahl.dev/docs/publisher-signing/) and
[Signing keys](https://github.com/rumahl/apps/blob/main/docs/signing-keys.md)
for the complete registration, approval, rotation and revocation flow.

## Publishing a release

Run the `rumahl-package CLI release` workflow with:

- `tag`: the release tag, for example `rumahl-package-v0.1.0`,
- `source-ref`: the `rumahl/rumahl` branch, tag or commit to build.

The workflow tests the crate, builds Linux x86_64 and aarch64 binaries, smoke
tests the host binary, writes `SHA256SUMS` and creates the GitHub Release in
this repository.
