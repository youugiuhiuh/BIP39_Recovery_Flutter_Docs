---
hide:
  - navigation
---

# BIP39 助记词恢复工具

<div align="center" markdown="1">

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Desktop-FF6B6B?style=for-the-badge)

一个安全、离线的 BIP39 助记词恢复工具。本应用程序帮助用户使用“点图（Dotmap）”方法（通过累加2的幂）来重构单词，从而恢复 BIP39 种子短语，确保在最后一步之前绝不以明文形式直接输入完整的种子短语。

[🚀 快速开始](guide/quick-start.md) • [📋 安装指南](guide/installation.md) • [📖 使用教程](guide/usage.md)

</div>

## 功能特性

- **100% 离线**: 无需网络连接，确保私钥安全。
- **安全输入**: 使用2的幂（例如 1, 2, 4, 8...）重构单词，避免直接键盘输入。
- **双模式**:
  - **1024 模式**: 使用最大到 1024 的幂。
  - **2048 模式**: 使用最大到 2048 的幂。
- **多平台支持**:
  - **Flutter 应用**: 支持 Android, iOS, Windows, Linux, macOS。
  - **Python 演示**: 用于桌面的独立脚本。
- **包含资源**: 包含适用于 1024 和 2048 模式的点图（Dotmap）PDF 文件。

## 项目结构

- `lib/`: Flutter 应用程序源代码。
- `Demo/`: Python 实现代码 (`bip39_recovery.py`)。
- `1024/`: 包含 1024 模式的点图 PDF。
- `2048/`: 包含 2048 模式的点图 PDF。

## 安全性

- 请在 **离线** 设备上运行此工具。
- 使用后请清空剪贴板并关闭应用程序。
- 如果您非常谨慎（在处理加密货币时应该如此），请验证源代码。

## 许可证

本项目采用 MIT 许可证。详情请参阅 [LICENSE](LICENSE) 文件。

## 贡献与反馈

欢迎提交 Issue 或 Pull Request 来改进本项目。

<div align="center" markdown="1">

[![GitHub Issues](https://img.shields.io/github/issues/ftdrtd/BIP39_Recovery_Flutter?style=for-the-badge)](https://github.com/ftdrtd/BIP39_Recovery_Flutter/issues)
[![GitHub Pull Requests](https://img.shields.io/github/issues-pr/ftdrtd/BIP39_Recovery_Flutter?style=for-the-badge)](https://github.com/ftdrtd/BIP39_Recovery_Flutter/pulls)

</div>
