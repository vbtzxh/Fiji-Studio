# Fiji Studio 1.1

Fiji Studio 1.1 is the rebranded app build.

## Build an IPA with GitHub Actions

1. Push this repository to GitHub.
2. Open the **Actions** tab.
3. Select **Build IPA** and run the workflow, or push a commit to trigger it.
4. Open the completed workflow run and download the **FijiStudio-ipa** artifact.

The app's display name is **Fiji Studio 1.1** and its app icon uses the supplied gold logo.

## Notes

- The existing bundle identifier and internal Xcode target are preserved to avoid unnecessarily changing the app's build configuration.
- The existing release URL in `docs/manifest.plist` is preserved. Update it if you move the project to a different GitHub repository.
- Signing credentials are not included. Configure signing separately in your own private environment if you need a signed IPA for installation.


## Version 1.1
- Updated Fiji Studio branding and app icon.
- Refreshed the project browser and template picker.
- Added custom project thumbnail photos and community-project link.
- Added long-press screen reordering controls.
