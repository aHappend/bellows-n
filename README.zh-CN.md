<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/logo-dark.svg">
    <img src="brand/logo.svg" width="420" alt="Vulcan">
  </picture>
  <h1>Bellows-N · 网络报文解析、流分类与传输 RTL 芯片家族</h1>
  <p><strong>以太网 CRC 校验卸载、协议头解析、RSS/TCAM 流表分类与多队列 QoS 调度 RTL 归档库</strong></p>
  <p>
    <img src="https://img.shields.io/badge/领域-高速网络数据通路_RTL-0f766e?style=flat-square" alt="Domain">
    <img src="https://img.shields.io/badge/状态-早期代际整洁归档-475569?style=flat-square" alt="Scope">
    <img src="https://img.shields.io/badge/开源协议-MIT-64748b?style=flat-square" alt="License">
  </p>
  <p>
    <a href="https://github.com/aHappend/vulcan-showcase"><strong>Vulcan 总览</strong></a> · <a href="https://github.com/aHappend/bellows-l">Bellows-L (LZ4)</a> · <a href="https://github.com/aHappend/billet-t">Billet-T (FFT)</a> · <a href="https://github.com/aHappend/billet-f">Billet-F (FIR)</a> · <a href="https://github.com/aHappend/crucible-g">Crucible-G (3D)</a> · <a href="https://github.com/aHappend/furnace-x">Furnace-X (DMA/CRC)</a> · <a href="https://github.com/aHappend/hammer-v">Hammer-V (RISC-V)</a> · <a href="https://github.com/aHappend/rivet-a">Rivet-A (AES-GCM)</a> · <a href="https://github.com/aHappend/rivet-h">Rivet-H (SHA-256)</a> · <a href="https://github.com/aHappend/swage-s">Swage-S (ISP)</a> · <a href="https://github.com/aHappend/sable">SABLE</a> · <a href="README.md"><strong>English</strong></a>
  </p>
</div>

---

**Bellows-N** 收录高速网络处理方向的 5 代 RTL 设计探索（`BELLOWS-N1` 至 `BELLOWS-N5`），涵盖帧校验、L2/L3/L4 协议头解析、RSS/TCAM 流分类与多队列服务质量（QoS）调度。原根目录冗余副本已统一去重归整至 [`archive-v2/`](archive-v2/README.zh-CN.md)。

| 代际型号 | 归档路径 | 微架构范围 |
| :--- | :--- | :--- |
| **BELLOWS-N1** | [`archive-v2/bellows-n1/`](archive-v2/bellows-n1/) | 流式以太网成帧与 FCS/CRC-32 线速校验 |
| **BELLOWS-N2** | [`archive-v2/bellows-n2/`](archive-v2/bellows-n2/) | L2/L3/L4 多层协议头解析与五元组提取流水线 |
| **BELLOWS-N3** | [`archive-v2/bellows-n3/`](archive-v2/bellows-n3/) | Toeplitz RSS 哈希与并行流表匹配分类 |
| **BELLOWS-N4** | [`archive-v2/bellows-n4/`](archive-v2/bellows-n4/) | 多队列赤字轮询（DRR）与优先级流量调度器 |
| **BELLOWS-N5** | [`archive-v2/bellows-n5/`](archive-v2/bellows-n5/) | 可靠传输分片重排与窗口控制数据通路 |
