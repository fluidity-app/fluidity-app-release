# Fluidity App Releases

This is the official download repository for **Fluidity App**. Fluidity App is
a closed-source application; the developers publish tested, versioned desktop
builds here so that users can download and install them.

Use the [Releases](releases) page to find the latest stable build or a
specific older version.

## Download Fluidity App

1. Open [Releases](releases).
2. Choose the release you want.
3. Under **Assets**, download the file for your operating system and device
   architecture.
4. Open the downloaded file and follow the installation prompts.

Example asset names:

```text
fluidity-v1.2.3-linux-x64.AppImage
fluidity-v1.2.3-macos-arm64.dmg
fluidity-v1.2.3-windows-x64.exe
```

If you are unsure which file to download, check the
platform information for your computer. Avoid downloading assets from comments,
forks, or unofficial mirrors.

## Stable and Pre-Release Builds

- **Stable:** Recommended for normal use.
- **Release candidate:** Nearly complete builds that may be used for final
  testing.
- **Beta:** Preview builds with new features that may contain bugs.
- **Aplha:** Preview builds under active development with breaking changes and bugs expected.

Please note that pre-release builds are intended for testing rather than everyday use.

## Verifying a Download

The developers publish SHA-256 checksums for distributed builds when available.
The checksum confirms that a downloaded file matches the published artifact.

Example checksum file:

```text
fluidity-v1.2.3-windows-x64-exe-checksums.txt
```

Download the checksum file, then compare its value with the checksum generated
locally for the app file. Exact verification commands vary by operating system.

Some releases may also include a digital signature. Follow the verification
instructions in those release notes before installing the app.

## Installing and Updating

Installation steps may differ by platform. The release notes include any
platform-specific requirements, upgrade instructions, and known issues.

To update:

1. Download the newest stable release.
2. Follow the upgrade instructions in that release.

## Reporting a Problem

If a build does not work as expected, open an issue and include:

- The release version, for example `v1.2.3`.
- The asset file that you downloaded.
- Your operating system and device architecture.
- Steps that reproduce the problem.
- The expected and actual behavior.
- Relevant logs or screenshots, with personal information removed.

Please describe the issue as it affects the downloaded build.

## Security

Only install builds published under the official Fluidity App release account
and repository. Before running an installer:

- Confirm the release name and asset filename.
- Read the release notes.
- Verify the SHA-256 checksum or signature when available.
- Report unexpected, missing, or suspicious release assets.

Never send credentials, private keys, or personal files in a bug report.