# LCC-Web-SDK

English | [中文](./README_zh.md)

[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?logo=discord&logoColor=white)](https://discord.gg/b99H8wjRaH)
[![Forum](https://img.shields.io/badge/Forum-Developer%20Community-orange)](https://developer.xgrids.com/#/forum)
[![Website](https://img.shields.io/badge/Website-xgrids.com-blue)](https://xgrids.com/intl/)

## Introduction

LCC Web SDK is the official development kit from XGRIDS for loading [LCC](https://github.com/xgrids/LCCWhitepaper) / [LCC2](https://github.com/xgrids/LCC2Whitepaper) files and rendering them as scenes on the web. It provides common features such as raycasting, point cloud switching, environment data switching, and detail rendering, and runs in major browsers including Chrome, Firefox, Safari, and Edge.

## Getting the SDK

You can install the SDK from npm or download the installation package.

### Install from npm

Install the package that matches your rendering engine.

Three.js:

```bash
npm install @xgrids-sdk/lcc-sdk-three
```

CesiumJS:

```bash
npm install @xgrids-sdk/lcc-sdk-cesium
```

### Download the installation package

Besides the SDK itself, the installation package includes sample code, which is a useful reference for your first integration.

[Download LCC Web SDK](https://www.xgrids.com/intl/support/download/lcc-for-web)

## Releases

See [Releases](https://github.com/xgrids/LCC-Web-SDK/releases) for what changed in each version.

## Features

- Large-scale real-world scenes with billions of Gaussians, enabled by LCC2 compression
- Major PC browsers: Chrome, Firefox, Safari, Edge
- Three.js and Cesium.js
- Separate base rendering and spherical harmonics rendering
- Turn spherical harmonics rendering on and off in real time
- Load environment data and show or hide it in real time
- Switch between point cloud and 3DGS rendering
- Raycasting, including mesh raycasting
- Collision detection
- Local data caching
- Global alpha adjustment
- Box and plane clipping
- Request verification for meta.lcc links that carry tokens
- WebXR / WebGL / WebGPU

## Open-Source Viewers

The following two open-source viewers are built on LCC Web SDK. They show how the SDK is used in a real project and can serve as a reference for integration.

| Engine | Project |
|---|---|
| Three.js | [lcc-viewer-for-three](https://github.com/xgrids/lcc-viewer-for-three) |
| CesiumJS | [lcc-viewer-for-cesium](https://github.com/xgrids/lcc-viewer-for-cesium) |


## Documentation

See the [LCC Web SDK documentation](https://docs.xgrids.com/en-us/07-plugin-sdk/03-web/latest/001-introduction.html) for details.

## Community

Join the discussion on the [developer forum](https://developer.xgrids.com/#/forum).

## About XGRIDS

XGRIDS is building the world's leading spatial intelligence platform, bridging the physical and digital worlds to provide the foundational infrastructure for AI to operate in real-world environments.

100+ invention patents power the AI-driven spatial-intelligence engine, multi-sensor SLAM, and 3D Gaussian Splatting workflows. 2000+ clients across surveying, construction, heritage preservation, and digital entertainment.

## Contact

- Email: enterprise@xgrids.com
- Website: [xgrids.com](https://xgrids.com/intl/lccUE)
- Discord: [discord.gg/b99H8wjRaH](https://discord.gg/b99H8wjRaH)
