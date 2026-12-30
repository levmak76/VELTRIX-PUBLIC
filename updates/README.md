# Update manifests

The client checks `latest.json` for the selected release channel.

Before a release is published:
1. Upload the installer/package to GitHub Releases.
2. Calculate SHA-256 for each package.
3. Add package URL, size, architecture, and SHA-256 to the manifest.
4. Publish the release and update the manifest only after validation.

The client must reject missing hashes, unsupported schema versions, downgrade attempts without explicit user consent, and packages whose hash does not match.
