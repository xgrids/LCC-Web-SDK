# LCC-Web-SDK

English | [中文](./README_zh.md)

[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?logo=discord&logoColor=white)](https://discord.gg/b99H8wjRaH)
[![Forum](https://img.shields.io/badge/Forum-Developer%20Community-orange)](https://developer.xgrids.com/#/forum)
[![Website](https://img.shields.io/badge/Website-xgrids.com-blue)](https://xgrids.com/intl/)

## Introduction

LCC Web SDK is the official 3DGS (3D Gaussian Splatting) development kit for the web from XGRIDS. Built on Three.js and CesiumJS, it loads and renders [LCC](https://github.com/xgrids/LCCWhitepaper) / [LCC2](https://github.com/xgrids/LCC2Whitepaper) scenes in the browser.

| Format | Extension | Description |
|---|---|---|
| LCC2 | `.lcc2` | XGRIDS proprietary format that supersedes LCC, with higher compression and support for large-scale real-world scenes with billions of Gaussians |
| LCC | `.lcc` | XGRIDS proprietary format |

## Features

- Three.js and CesiumJS
- Major PC browsers, including Chrome, Firefox, Safari, and Edge
- WebGL, WebGPU, and WebXR
- Perspective and orthographic projection
- Separate base rendering and spherical harmonics rendering, with spherical harmonics toggled on or off in real time
- Switch between point cloud and 3DGS rendering
- Load environment data and show or hide it in real time
- Model transforms
- Raycasting, including mesh raycasting
- Collision detection
- Local data caching
- Global alpha adjustment
- Box and plane clipping
- Request verification for meta.lcc links that carry tokens

## Installation

### Install the SDK

Install the package that matches your rendering engine.

Three.js:

```bash
npm install @xgrids-sdk/lcc-sdk-three
```

CesiumJS:

```bash
npm install @xgrids-sdk/lcc-sdk-cesium
```

### Quick start with a sample project

Use the scaffold to quickly create a sample LCC Viewer project built on Three.js or CesiumJS:

```bash
npm create @xgrids-sdk/lcc-viewer@latest
```

## Documentation

See the [LCC Web SDK documentation](https://docs.xgrids.com/en-us/07-plugin-sdk/03-web/latest/001-introduction.html) for integration guides and the API reference. For what changed in each version, see [Releases](https://github.com/xgrids/LCC-Web-SDK/releases).

## Sample Viewers

The following two open-source viewers are built on LCC Web SDK. They show how the SDK is used in real projects and can serve as a reference for integration.

| Engine | Project |
|---|---|
| Three.js | [lcc-viewer-for-three](https://github.com/xgrids/lcc-viewer-for-three) |
| CesiumJS | [lcc-viewer-for-cesium](https://github.com/xgrids/lcc-viewer-for-cesium) |

## About XGRIDS

XGRIDS is building the world's leading spatial intelligence platform, bridging the physical and digital worlds to provide the foundational infrastructure for AI to operate in real-world environments.

XGRIDS holds more than 100 invention patents covering its AI spatial intelligence engine, multi-sensor SLAM, and 3D Gaussian Splatting workflows, and serves more than 2,000 clients across surveying, construction, heritage preservation, and digital entertainment.

## Community and Contact

- Developer forum: [developer.xgrids.com](https://developer.xgrids.com/#/forum)
- Discord: [discord.gg/b99H8wjRaH](https://discord.gg/b99H8wjRaH)
- Email: enterprise@xgrids.com
- Website: [xgrids.com](https://xgrids.com/intl/)
