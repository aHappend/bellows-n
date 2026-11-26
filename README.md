<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/logo-dark.svg">
    <img src="brand/logo.svg" width="420" alt="Vulcan">
  </picture>
  <h1>Bellows-N · Network Parsing, Classification & Transport RTL</h1>
  <p><strong>Packet CRC Offload, Header Parsing, RSS/TCAM Classification & QoS Scheduling RTL Archive</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Domain-Packet_Networking_RTL-0f766e?style=flat-square" alt="Domain">
    <img src="https://img.shields.io/badge/Scope-Pre--3.0_Design_Archive-475569?style=flat-square" alt="Scope">
    <img src="https://img.shields.io/badge/License-MIT-64748b?style=flat-square" alt="License">
  </p>
  <p>
    <a href="https://github.com/aHappend/vulcan-showcase"><strong>Vulcan Showcase</strong></a> · <a href="https://github.com/aHappend/bellows-l">Bellows-L (LZ4)</a> · <a href="https://github.com/aHappend/billet-t">Billet-T (FFT)</a> · <a href="https://github.com/aHappend/billet-f">Billet-F (FIR)</a> · <a href="https://github.com/aHappend/crucible-g">Crucible-G (3D)</a> · <a href="https://github.com/aHappend/furnace-x">Furnace-X (DMA/CRC)</a> · <a href="https://github.com/aHappend/hammer-v">Hammer-V (RISC-V)</a> · <a href="https://github.com/aHappend/rivet-a">Rivet-A (AES-GCM)</a> · <a href="https://github.com/aHappend/rivet-h">Rivet-H (SHA-256)</a> · <a href="https://github.com/aHappend/swage-s">Swage-S (ISP)</a> · <a href="https://github.com/aHappend/sable">SABLE</a> · <a href="README.zh-CN.md"><strong>简体中文</strong></a>
  </p>
</div>

---

**Bellows-N** houses packet-networking RTL explorations (`BELLOWS-N1` through `BELLOWS-N5`), covering Ethernet CRC offload, L2/L3/L4 header parsing, RSS/TCAM flow lookup, and credit-scheduled packet queuing. All duplicate directories have been consolidated into a single clean [`archive-v2/`](archive-v2/README.md) hierarchy.

| Variant | Archive Directory | Architectural Scope |
| :--- | :--- | :--- |
| **BELLOWS-N1** | [`archive-v2/bellows-n1/`](archive-v2/bellows-n1/) | Streaming packet framing & FCS/CRC-32 validation |
| **BELLOWS-N2** | [`archive-v2/bellows-n2/`](archive-v2/bellows-n2/) | L2/L3/L4 header parser & tuple extraction pipeline |
| **BELLOWS-N3** | [`archive-v2/bellows-n3/`](archive-v2/bellows-n3/) | Toeplitz RSS hashing & parallel flow classification |
| **BELLOWS-N4** | [`archive-v2/bellows-n4/`](archive-v2/bellows-n4/) | Multi-queue DRR/QoS traffic scheduler |
| **BELLOWS-N5** | [`archive-v2/bellows-n5/`](archive-v2/bellows-n5/) | Reliable transport framing & congestion-window datapath |
