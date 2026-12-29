# LCC-Web-SDK

[English](./README.md) | 中文

[![Discord](https://img.shields.io/badge/Discord-加入社区-5865F2?logo=discord&logoColor=white)](https://discord.gg/b99H8wjRaH)
[![Forum](https://img.shields.io/badge/论坛-开发者社区-orange)](https://developer.xgrids.cn/#/forum)
[![Website](https://img.shields.io/badge/官网-xgrids.com-blue)](https://xgrids.com/intl)

## 介绍

LCC Web SDK 是其域官方提供的 LCC 开发套件，用于在 Web 端加载 [LCC](https://github.com/xgrids/LCCWhitepaper) / [LCC2](https://github.com/xgrids/LCC2Whitepaper) 文件并渲染场景。SDK 提供射线检测、点云切换、环境数据切换、细节渲染等常用功能，支持 Chrome、Firefox、Safari、Edge 等主流浏览器。

## SDK 获取

可以通过 npm 安装，也可以下载安装包。

### 通过 npm 安装

根据使用的引擎，安装对应的包。

Three.js：

```bash
npm install @xgrids-sdk/lcc-sdk-three
```

CesiumJS：

```bash
npm install @xgrids-sdk/lcc-sdk-cesium
```

### 下载安装包

安装包除了 SDK 本身，还附带示例代码，适合第一次接入时参考。

[LCC Web SDK 下载](https://www.xgrids.com/intl/support/download/lcc-for-web)

## 版本发布

各版本的更新内容请查看 [Releases](https://github.com/xgrids/LCC-Web-SDK/releases)。

## 开源 Viewer

以下两个开源 Viewer 基于 LCC Web SDK 开发，演示了 SDK 在实际项目中的用法，可以作为接入参考。

| 引擎 | 项目 |
|---|---|
| Three.js | [lcc-viewer-for-three](https://github.com/xgrids/lcc-viewer-for-three) |
| CesiumJS | [lcc-viewer-for-cesium](https://github.com/xgrids/lcc-viewer-for-cesium) |

## 特性

- 借助 LCC2 的高压缩率，支持十亿级高斯的大规模真实场景
- 支持主流 PC 浏览器：Chrome、Firefox、Safari、Edge
- 支持 Three.js 和 Cesium.js
- 支持基础渲染与球谐渲染分离
- 支持实时开启和关闭球谐渲染
- 支持加载环境数据，并可实时显示或隐藏
- 支持点云与 3DGS 渲染切换
- 支持射线检测，包括 Mesh 射线检测
- 支持碰撞检测
- 支持本地数据缓存
- 支持全局 Alpha 调整
- 支持 Box 裁切和平面裁切
- 支持对带 token 的 meta.lcc 文件链接进行请求校验
- 支持 WebXR / WebGL / WebGPU

## 文档

详细文档请查阅 [LCC Web SDK 文档](https://docs.xgrids.com/en-us/07-plugin-sdk/03-web/latest/001-introduction.html)。

## 论坛

欢迎在 [开发者论坛](https://developer.xgrids.cn/#/forum) 交流讨论。

## 关于XGRIDS其域创新

XGRIDS 致力于构建全球领先的空间智能平台，连接物理世界与数字世界，为AI在真实环境中运行提供基础设施。

100余项发明专利驱动着AI空间智能引擎、多传感器SLAM及3D高斯泼溅工作流。2000+客户覆盖测绘、建筑、文化遗产保护和数字娱乐领域。

## 联系方式

- 邮箱：enterprise@xgrids.com
- 官网：[xgrids.com](https://xgrids.com/intl/lccUE)
- Discord：[discord.gg/b99H8wjRaH](https://discord.gg/b99H8wjRaH)
