# Bentley Playz Fast Food — SMAPI Component

<p align="center">
  <img src="https://img.shields.io/badge/BentleyPlayz-Creator-8B5CF6?style=for-the-badge" alt="BentleyPlayz Creator" />
  <img src="https://img.shields.io/badge/Stardew%20Valley-1.6-2EA44F?style=for-the-badge" alt="Stardew Valley 1.6" />
  <img src="https://img.shields.io/badge/SMAPI-4.x-2563EB?style=for-the-badge" alt="SMAPI 4.x" />
  <img src="https://img.shields.io/github/actions/workflow/status/bentleyplayz59-creator/mcd1/main.yml?branch=main&style=for-the-badge&label=build" alt="Build status" />
</p>

<p align="center">
  <a href="https://nightly.link/bentleyplayz59-creator/mcd1/workflows/main/main/BentleyPlayz-Smapi-DLL.zip"><img src="https://img.shields.io/badge/DOWNLOAD-Latest%20Build-16A34A?style=for-the-badge&logo=githubactions" alt="Download latest SMAPI component artifact" /></a>
  <a href="https://discord.gg/g88sJZpdq9">Discord Support</a>
  <a href="https://github.com/bentleyplayz59-creator/mcd1/releases"><img src="https://img.shields.io/badge/RELEASES-GitHub-7C3AED?style=for-the-badge&logo=github" alt="GitHub Releases" /></a>
</p>

This repository contains the SMAPI component for Bentley Playz Fast Food & Useful Stuff. The manifest identifies the component as version 3.8.0 and describes door locking and entrance rules, Windex damage, and the first-time update announcement.

## Important: component, not standalone mod

This repository builds the SMAPI DLL component. It is intended to be installed together with the matching Content Patcher pack. The DLL by itself is not the complete Bentley's Fast Food mod.

The current workflow uploads the build output as the BentleyPlayz-Smapi-DLL Actions artifact and also preserves build output in the repository's built directory. Version tags publish a GitHub Release containing the raw DLL component. This project is undergoing upgrade work, so releases are development components rather than standalone mod packages.

## Build

GitHub Actions builds the project using the SMAPI build environment. The latest successful build artifact is linked above.

## Support

For help, join the [BentleyPlayz Discord Support Server](https://discord.gg/g88sJZpdq9).
