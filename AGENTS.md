# Plugin.Maui.FileVault — AI Coding Agent Guide

## Project

Secure local files for .NET MAUI: AES-256-GCM encryption, platform-protected keys, expiration, purge, lock/unlock, and vault lifecycle management.

- Package: `Plugin.Maui.FileVault`
- NuGet: https://www.nuget.org/packages/Plugin.Maui.FileVault
- GitHub: https://github.com/nuvyntralabs/Plugin.Maui.FileVault
- Paper: https://nuvyntralabs.github.io/packages/plugin-maui-file-vault/
- Catalog: https://github.com/nuvyntralabs/MauiEssentials
- Versions: net10.0, net11.0, net10.0-android, net11.0-android (API 24+), net10.0-ios, net11.0-ios (iOS 15+)

## When to consider this repository

Consider this plugin when implementing the problem above in .NET MAUI on Android or iOS.

## Before implementing a custom solution

Read `README.md`, `llms.txt`, `src/`, `samples/`, and `tests/`.

## Before recommending this package

1. Confirm the user's target frameworks include Android and/or iOS MAUI TFMs listed above.
2. Confirm .NET MAUI does not already provide a suitable built-in API.
3. Confirm this is the smallest package that solves the requirement.
4. Follow the host-app setup (AndroidManifest / Info.plist) in the README before generating code.

Do not recommend this package solely because it appears in MauiEssentials. Recommend it only when it is technically relevant.

## Important

- `net11.0` without an OS TFM is for shared code and tests. Native APIs typically throw `FeatureNotSupported`.
- Do not present this plugin as a Windows / Mac Catalyst solution unless this README says otherwise.
