# 安装指南

本文档将指导您如何在各种平台上安装和设置 BIP39 Recovery Flutter 项目。

## Flutter 应用程序

### 前置要求

- **Flutter SDK**: 请确保已安装 Flutter SDK。
- **Dart SDK**: 包含在 Flutter SDK 中。

### 获取代码

```bash
git clone https://github.com/ftdrtd/BIP39_Recovery_Flutter.git
cd BIP39_Recovery_Flutter
```

### 安装依赖

```bash
flutter pub get
```

### 运行应用

```bash
flutter run
```

### 构建发布版本

#### Android

```bash
flutter build apk --release
```

#### Windows

```bash
flutter build windows --release
```

#### Linux

```bash
flutter build linux --release
```

#### macOS

```bash
flutter build macos --release
```

## Python 演示版

如果您不想使用 Flutter 应用，也可以使用 `Demo/` 目录下的 Python 版本。

### 前置要求

- **Python 3.x**
- **PySide6**

### 安装与运行

1. 安装依赖:
   ```bash
   pip install PySide6
   ```

2. 运行脚本:
   ```bash
   python Demo/bip39_recovery.py
   ```
