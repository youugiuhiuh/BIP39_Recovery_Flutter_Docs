# BIP39 Recovery Flutter 文档

这是 [BIP39 Recovery Flutter](https://github.com/ftdrtd/BIP39_Recovery_Flutter) 项目的官方文档仓库。

## 项目简介

一个安全、离线的 BIP39 助记词恢复工具。本应用程序帮助用户使用“点图（Dotmap）”方法（通过累加2的幂）来重构单词，从而恢复 BIP39 种子短语，确保在最后一步之前绝不以明文形式直接输入完整的种子短语。

## 文档内容

- [🚀 快速开始](docs/guide/quick-start.md)
- [📋 安装指南](docs/guide/installation.md)
- [📖 使用教程](docs/guide/usage.md)
- [📚 BIP39 标准参考](docs/reference/bip39-standard.md)

## 本地预览文档

本项目使用 [MkDocs](https://www.mkdocs.org/) 构建。

1. 安装依赖:
   ```bash
   pip install mkdocs-material
   ```

2. 启动本地服务器:
   ```bash
   mkdocs serve
   ```

3. 在浏览器中访问 `http://127.0.0.1:8000`。
