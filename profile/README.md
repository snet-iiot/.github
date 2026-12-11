<p align="center">
  <img src="https://raw.githubusercontent.com/snet-iiot/.github/main/profile/assets/snet-hero.svg" width="900" alt="Snet · Industrial IoT">
</p>

<h1 align="center">让工业设备互联，让工业数据流动</h1>

<p align="center">Advancing Industrial IoT by connecting devices and making industrial data flow.</p>

<p align="center">
  <a href="https://www.snet.cn/"><img alt="官网" src="https://img.shields.io/badge/🌐-官网-155E75?style=flat-square"></a>
  <a href="https://docs.snet.cn/"><img alt="开发文档" src="https://img.shields.io/badge/📖-开发文档-0E7490?style=flat-square"></a>
  <a href="https://www.bilibili.com/video/BV1gskrzxE85/"><img alt="B 站实操" src="https://img.shields.io/badge/▶-B站实操-0F766E?style=flat-square"></a>
</p>

## 从工业现场，到数据应用

**设备接入 → 数据采集 → 消息转发 → 业务应用**

从 PLC 等现场设备采集数据，按需要通过 MQTT、OPC UA 或 Web API 交给上层系统。现场调试可以独立验证协议读写和消息收发，工业质检则有从标注到推理的开源工具。

## 核心项目

| 项目 | 可以用它做什么 | 快速入口 |
| :--- | :--- | :--- |
| **[Daq](https://github.com/shunnet/Daq)** · 工业数采 | 配置设备与点位，合并读取请求，通过 MQTT、OPC UA 或 Web API 提供采集数据。 | [下载](https://github.com/shunnet/Daq/releases/latest) · [B 站实操](https://www.bilibili.com/video/BV1gskrzxE85/) |
| **[Debug](https://github.com/shunnet/Debug)** · 协议调试 | 调试 Modbus、S7、OPC UA 和 MQTT，用回读验证设备写入是否生效。 | [下载](https://github.com/shunnet/Debug/releases/latest) · [B 站实操](https://www.bilibili.com/video/BV19wkHzzE2D/) |
| **[VisualIdentity](https://github.com/shunnet/VisualIdentity)** · 工业视觉 | 用 SAM 辅助标注，用 YOLO 识别已知缺陷，用 Anomalib 定位异常，支持 ONNX 验证与 API 推理。 | [下载](https://github.com/shunnet/VisualIdentity/releases/latest) |

### 开发工具

- **[WpfMUI](https://github.com/shunnet/WpfMUI)**：用于构建 .NET 工业桌面应用的 WPF 基础设施与控件库。
- **[SKILLS](https://github.com/shunnet/SKILLS)**：面向 AI Agent 的 Snet 开发技能，覆盖数采、消息通信、插件开发和 WPF。

---

<p align="center">
  <a href="https://www.snet.cn/">官网</a> ·
  <a href="https://docs.snet.cn/">文档</a> ·
  <a href="https://blog.snet.cn/">技术博客</a> ·
  <a href="https://github.com/shunnet">项目作者 Shun</a>
</p>
