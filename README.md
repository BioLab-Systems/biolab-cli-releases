# BioLab CLI for macOS

BioLab CLI is a [proprietary public preview](LICENSE.md) for personal and internal evaluation.
[Download the Apple silicon release](https://github.com/BioLab-Systems/biolab-cli-releases/releases/tag/v0.0.1-preview.edc0344) or install it with Homebrew.

The BioLab command-line client (`biolab`) connects to BioLab.run workspaces
and projects. This preview supports **Apple silicon Macs (arm64)**.

## Homebrew

### One-time setup

Use current Homebrew. Review the [cask](https://github.com/BioLab-Systems/biolab-homebrew/blob/main/Casks/biolab.rb) before trusting
it. The second command trusts only this cask.

```sh
brew tap biolab-systems/biolab https://github.com/BioLab-Systems/biolab-homebrew
brew trust --cask biolab-systems/biolab/biolab
```

### Install

```sh
brew install biolab
biolab --version
```

The preview prints `biolab 0.0.1`. To disambiguate another package with
the same name, use `brew install --cask biolab-systems/biolab/biolab`.

## Manual download

Open [GitHub Releases](https://github.com/BioLab-Systems/biolab-cli-releases/releases)
and find version `v0.0.1-preview.edc0344`. Download one of the following
packages and the three verification files from that release, plus
`THIRD-PARTY-NOTICES.txt`.

| Package | File |
| --- | --- |
| Recommended disk image | `biolab-0.0.1-preview.edc0344-macos-arm64.dmg` |
| ZIP archive | `biolab-0.0.1-preview.edc0344-macos-arm64-signed.zip` |
| File hashes | `SHA256SUMS` |
| Manifest signature | `SHA256SUMS.sig` |
| Release public key | `biolab-cli.pub` |

Both packages contain the same Apple Developer ID-signed and notarized
executable. The disk image also has an attached Apple notarization ticket.

## Verify before installing

Keep the downloaded files together in a dedicated folder and open Terminal
there. Obtain the trusted SHA-256 fingerprint of the release public key
through an independently authenticated BioLab channel. The expected
PEM file fingerprint for this preview is
`193e48ae442b17ad8e9771d369d99c454bf49700a08530e5ac92a298714fcfa2`.
Confirm that value independently before using it.

Set `BIOLAB_RELEASE_KEY_SHA256` to that fingerprint (64 lowercase hex
characters). Verify the key, the signed checksum manifest, and the exact
package you downloaded. Choose the DMG or ZIP filename on the first line.

```sh
package=biolab-0.0.1-preview.edc0344-macos-arm64.dmg
(
  set -eu
  test -n "${BIOLAB_RELEASE_KEY_SHA256:?Set the independently confirmed fingerprint first}"
  test "$(shasum -a 256 biolab-cli.pub | awk '{print $1}')" = "$BIOLAB_RELEASE_KEY_SHA256"
  openssl dgst -sha384 -verify biolab-cli.pub -signature SHA256SUMS.sig SHA256SUMS
  expected=$(awk -v f="$package" '$2 == f && NF == 2 { print $1 }' SHA256SUMS)
  test "$(printf '%s' "$expected" | wc -c | tr -d ' ')" = 64
  test "$(shasum -a 256 "$package" | awk '{print $1}')" = "$expected"
  echo 'Package and signature verified.'
)
```

Continue only if the last line confirms verification. Stop if any check
fails. If you cannot independently establish the key fingerprint, obtain
it from BioLab support before proceeding.

### Install from the DMG (recommended)

Check the verified disk image with Gatekeeper.

```sh
spctl --assess --type open --context context:primary-signature \
  --ignore-cache --no-cache -vv \
  biolab-0.0.1-preview.edc0344-macos-arm64.dmg
```

Expect acceptance with source `Notarized Developer ID`. Open the image
in Finder, copy the `biolab` file to a dedicated folder under your home
directory, and eject the image.

Inside that folder, verify the copied executable and run it.

```sh
(
  set -eu
  codesign --verify --strict --verbose=2 -R='notarized' --check-notarization ./biolab
  ./biolab --version
  ./biolab --help
)
```

The expected version is `biolab 0.0.1`. You can add the installation
folder to your shell's PATH to invoke `biolab` from any directory.

### Install from the ZIP

After checking the ZIP filename against the signed manifest, extract it
in Finder to a new folder. Check the extracted `biolab` and try the same
`codesign`, version and help commands above. The executable has a
notarization record available through Apple, so this check may need
internet access.

The Gatekeeper app assessment (`spctl --type execute`) can reject
standalone executables even when their signatures and notarization records
are valid. Use the disk image for the Gatekeeper download assessment and
the code-signature check above for the standalone tool. If macOS blocks a
launch, stop and report the message to BioLab support.

## Connect to the test environment

Use an expiring API key linked to your intended test project. Ask your
project administrator for Read access and any additional file permissions
required for the task. Inject the key into your shell environment through
your secret manager as `BIOLAB_TEST_API_KEY`. Keep API keys out of command
arguments and shell history.

The examples use the test environment. Replace the sample slugs and
filenames using your own test project.

```sh
biolab auth status --test
biolab workspaces list --test
biolab projects list --workspace demo --test
biolab samples list --workspace demo --project pilot --test
biolab runs list --workspace demo --project pilot --json --test
```

The client can list and inspect project files and resume individual file
downloads. File scopes `files:list` and `files:download` must be enabled
for the key. Uploads to Drive and existing samples require separate
permissions and are available on test. The preview is intended for
evaluation with test data. Production compatibility and transfers on
other platforms require further validation.

See the release notes for transfer details and known limitations.
