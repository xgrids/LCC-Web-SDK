# LCC-Web-SDK

[English](./README.md) | 中文

[![Discord](https://img.shields.io/badge/Discord-加入社区-5865F2?logo=discord&logoColor=white)](https://discord.gg/b99H8wjRaH)
[![Forum](https://img.shields.io/badge/论坛-开发者社区-orange)](https://developer.xgrids.cn/#/forum)
[![Website](https://img.shields.io/badge/官网-xgrids.com-blue)](https://xgrids.com/intl)

## 介绍

LCC Web SDK 是 XGRIDS（其域创新）官方推出的 3DGS（3D Gaussian Splatting）Web 开发套件，基于 Three.js 和 CesiumJS，用于在浏览器中加载并渲染 [LCC](https://github.com/xgrids/LCCWhitepaper) / [LCC2](https://github.com/xgrids/LCC2Whitepaper) 格式的场景。

| 格式 | 扩展名 | 说明 |
|---|---|---|
| LCC2 | `.lcc2` | XGRIDS 自研格式，取代 LCC，压缩率更高，支持十亿级高斯的大规模真实场景 |
| LCC | `.lcc` | XGRIDS 自研格式 |

## 特性

- 支持 Three.js 和 CesiumJS
- 支持 Chrome、Firefox、Safari、Edge 等主流 PC 浏览器
- 支持 WebGL、WebGPU 和 WebXR
- 支持透视和正交投影
- 基础渲染与球谐渲染分离，可实时开启或关闭球谐渲染
- 支持点云与 3DGS 渲染模式切换
- 支持加载环境数据，并可实时显示或隐藏
- 支持模型变换
- 支持射线检测，包括 Mesh 射线检测
- 支持碰撞检测
- 支持本地数据缓存
- 支持全局 Alpha 调整
- 支持 Box 裁切和平面裁切
- 支持对带 token 的 meta.lcc 文件链接进行请求校验

## 安装

### 安装 SDK

根据使用的引擎安装对应的包。

Three.js：

```bash
npm install @xgrids-sdk/lcc-sdk-three
```

CesiumJS：

```bash
npm install @xgrids-sdk/lcc-sdk-cesium
```

### 快速创建示例项目

使用脚手架快速创建一个基于 Three.js 或 CesiumJS 的 LCC Viewer 示例项目：

```bash
npm create @xgrids-sdk/lcc-viewer@latest
```

## 文档

完整的接入说明和 API 参考请查阅 [LCC Web SDK 文档](https://docs.xgrids.com/zh-cn/07-plugin-sdk/03-web/latest/001-introduction.html)，各版本更新内容见 [Releases](https://github.com/xgrids/LCC-Web-SDK/releases)。

## 示例 Viewer

以下两个开源 Viewer 基于 LCC Web SDK 开发，展示了 SDK 在实际项目中的用法，可作为接入参考。

| 引擎 | 项目 |
|---|---|
| Three.js | [lcc-viewer-for-three](https://github.com/xgrids/lcc-viewer-for-three) |
| CesiumJS | [lcc-viewer-for-cesium](https://github.com/xgrids/lcc-viewer-for-cesium) |

## 关于 XGRIDS 其域创新

XGRIDS 致力于构建全球领先的空间智能平台，连接物理世界与数字世界，为 AI 在真实环境中运行提供基础设施。

公司拥有 100 余项发明专利，覆盖 AI 空间智能引擎、多传感器 SLAM 及 3D 高斯泼溅工作流，服务 2000 多家客户，涵盖测绘、建筑、文化遗产保护和数字娱乐等领域。

## 社区与联系方式

- 开发者论坛：[developer.xgrids.cn](https://developer.xgrids.cn/#/forum)
- Discord：[discord.gg/b99H8wjRaH](https://discord.gg/b99H8wjRaH)
- 邮箱：enterprise@xgrids.com
- 官网：[xgrids.com](https://xgrids.com/intl)
