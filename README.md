# Android Apps

Central public distribution repository for Android applications by fixoobzh.

## Structure

- GitHub Releases contain installable APK files.
- `apps.json` is the public update catalogue consumed by applications.
- Each application has a stable identifier and its own version sequence.

## Applications

| App ID | Application | Source repository |
|---|---|---|
| `image-viewer-56` | Image viewer 56 | Private: `fixoobzh/image-viewer-56` |

## Release naming

Use tags in the form `<app-id>-v<version>`, for example:

`image-viewer-56-v1.6`

Attach the APK to the matching GitHub Release. Keep Android package IDs and signing certificates stable between updates.

## Update catalogue

Applications should read the raw `apps.json` file from the `main` branch. The `downloadUrl` should point to the APK asset attached to a public GitHub Release.

Only publish APKs intended for public distribution. Never commit signing keys, passwords, access tokens, or private source code here.
