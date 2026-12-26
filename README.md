# BioLab CLI for macOS

**[Download for Mac](https://github.com/BioLab-Systems/biolab-cli-releases/releases/download/v0.2.0-preview.1/biolab-0.2.0-macos-arm64.pkg)** · 0.2.0 preview · Apple silicon · macOS 11 or later · 2 MB

BioLab CLI lets you check runs, browse results and resume project file transfers from Terminal.
This [proprietary public preview](LICENSE.md) is for personal and internal evaluation with synthetic data.
Use `--test` on each API command. The CLI selects the live API by default.

## Install the Mac package

1. Choose one installation method. If you use the Homebrew cask, remove it with `brew uninstall --cask biolab` before switching. Check for other copies with `type -a biolab`.
2. [Download the installer](https://github.com/BioLab-Systems/biolab-cli-releases/releases/download/v0.2.0-preview.1/biolab-0.2.0-macos-arm64.pkg). Check the Apple signature and publisher below. Open the package in Finder and follow the prompts. Administrator approval installs the CLI for all users.
3. Open a new Terminal window. Run `biolab --version` and expect `biolab 0.2.0`. Run `biolab --help` to see the commands.

The command is installed at `/usr/local/bin/biolab`. [Third-party notices](https://github.com/BioLab-Systems/biolab-cli-releases/releases/download/v0.2.0-preview.1/THIRD-PARTY-NOTICES.txt) are installed at `/usr/local/share/doc/biolab/THIRD-PARTY-NOTICES.txt`.

## Verify the Mac installer

Run these commands in the folder containing your download.

```sh
pkg=biolab-0.2.0-macos-arm64.pkg
pkgutil --check-signature "$pkg"
spctl --assess --type install -vv "$pkg"
shasum -a 256 "$pkg"
```

Look for Developer ID Installer **Biswa Bijaya Samal (5A25N2E6NB)** and an accepted Gatekeeper assessment. Stop if macOS displays a security warning.
The SHA-256 of the stapled package is `767e62c41b9c99546400fa0397a83aba3ef565a7e252639fc3d4d9a7f3bed0d0`.
The [separate checksum](https://github.com/BioLab-Systems/biolab-cli-releases/releases/download/v0.2.0-preview.1/biolab-0.2.0-macos-arm64.pkg.sha256) is unsigned. Apple signed-package verification and notarization apply to this installer.
The signed manifest for the earlier DMG and ZIP covers only that earlier release.

## Homebrew alternative

The [BioLab cask](https://github.com/BioLab-Systems/homebrew-biolab/blob/main/Casks/biolab.rb) installs the same `biolab 0.2.0` from a signed and notarized disk image.

```sh
brew install --cask biolab-systems/biolab/biolab
```

For the earlier 0.0.1 disk image, ZIP and signed verification files, use the [original preview instructions](https://github.com/BioLab-Systems/biolab-cli-releases/blob/v0.0.1-preview.edc0344/README.md#verify-before-installing).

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
