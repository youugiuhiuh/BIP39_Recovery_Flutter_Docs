# API 概览

本文档提供 BIP39 Recovery Flutter 应用的开发者 API 参考。

## 概述

BIP39 Recovery Flutter 提供了完整的 BIP39 助记词验证和处理功能，包括：

- 助记词验证
- 种子生成
- 密钥派生
- 多语言支持

## 核心 API

### Bip39Validator 类

主要的验证器类，用于验证 BIP39 助记词。

#### 方法

##### validateMnemonic(mnemonic: String): ValidationResult

验证助记词的有效性。

**参数**:
- `mnemonic`: 要验证的助记词字符串

**返回**: `ValidationResult` 对象，包含验证结果和详细信息

**示例**:
```dart
final validator = Bip39Validator();
final result = validator.validateMnemonic('abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about');

if (result.isValid) {
  print('助记词有效');
  print('单词数量: ${result.wordCount}');
  print('语言: ${result.language}');
} else {
  print('验证失败: ${result.errorMessage}');
}
```

##### generateMnemonic(wordCount: int, language: Language): String

生成新的随机助记词。

**参数**:
- `wordCount`: 单词数量（12、18 或 24）
- `language`: 助记词语言

**返回**: 生成的助记词字符串

**示例**:
```dart
final validator = Bip39Validator();
final mnemonic = validator.generateMnemonic(12, Language.english);
print('生成的助记词: $mnemonic');
```

##### mnemonicToSeed(mnemonic: String, passphrase: String): Uint8List

将助记词转换为种子。

**参数**:
- `mnemonic`: 助记词字符串
- `passphrase`: 可选的密码短语

**返回**: 种子字节数组

**示例**:
```dart
final seed = validator.mnemonicToSeed(mnemonic, 'optional passphrase');
print('种子: ${seed.toHexString()}');
```

### ValidationResult 类

验证结果数据类。

#### 属性

- `isValid`: bool - 验证是否通过
- `errorMessage`: String? - 错误信息（如果验证失败）
- `wordCount`: int - 助记词单词数量
- `language`: Language - 助记词语言
- `entropyBits`: int - 熵的位数
- `checksumValid`: bool - 校验和是否正确
- `derivationPath`: String - 默认派生路径

### 支持的语言

```dart
enum Language {
  english,
  chinese,
  spanish,
  french,
  // 更多语言...
}
```

## 使用示例

### 基本验证

```dart
import 'package:bip39_recovery_flutter/bip39_recovery_flutter.dart';

void main() {
  final validator = Bip39Validator();
  
  // 验证现有助记词
  final mnemonic = 'abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about';
  final result = validator.validateMnemonic(mnemonic);
  
  print('验证结果: ${result.isValid ? "通过" : "失败"}');
  if (!result.isValid) {
    print('错误: ${result.errorMessage}');
  }
}
```

### 生成新助记词

```dart
void generateNewMnemonic() {
  final validator = Bip39Validator();
  
  // 生成 12 个单词的助记词
  final mnemonic12 = validator.generateMnemonic(12, Language.english);
  print('12 词助记词: $mnemonic12');
  
  // 生成 24 个单词的助记词
  final mnemonic24 = validator.generateMnemonic(24, Language.english);
  print('24 词助记词: $mnemonic24');
}
```

### 种子派生

```dart
void deriveSeed() {
  final validator = Bip39Validator();
  final mnemonic = 'abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about';
  
  // 不使用密码短语
  final seed = validator.mnemonicToSeed(mnemonic);
  
  // 使用密码短语
  final seedWithPassphrase = validator.mnemonicToSeed(mnemonic, 'my passphrase');
  
  print('种子 (无密码): ${seed.toHexString()}');
  print('种子 (有密码): ${seedWithPassphrase.toHexString()}');
}
```

## 错误处理

### 常见错误类型

```dart
enum ValidationError {
  invalidWord,
  invalidLength,
  checksumMismatch,
  unsupportedLanguage,
  emptyInput,
}
```

### 错误处理示例

```dart
void handleValidation() {
  final validator = Bip39Validator();
  final result = validator.validateMnemonic('invalid word list here');
  
  if (!result.isValid) {
    switch (result.errorType) {
      case ValidationError.invalidWord:
        print('包含无效单词');
        break;
      case ValidationError.checksumMismatch:
        print('校验和不匹配');
        break;
      case ValidationError.invalidLength:
        print('助记词长度不正确');
        break;
      default:
        print('未知错误');
    }
  }
}
```

## 性能考虑

### 验证性能

- 12 词助记词验证：< 10ms
- 18 词助记词验证：< 20ms  
- 24 词助记词验证：< 30ms

### 内存使用

- 英文词库：~200KB
- 缓存优化：自动清理未使用的词库

## 配置选项

### 验证选项

```dart
class ValidationOptions {
  final bool enableAutoCorrection;  // 启用自动纠错
  final bool strictMode;           // 严格模式
  final Language preferredLanguage; // 首选语言
  final int maxWordCount;          // 最大单词数
}
```

### 使用配置

```dart
final options = ValidationOptions(
  enableAutoCorrection: true,
  strictMode: false,
  preferredLanguage: Language.english,
  maxWordCount: 24,
);

final validator = Bip39Validator(options: options);
```

## 线程安全

所有 API 方法都是线程安全的，可以在多线程环境中安全使用。

## 平台支持

- ✅ Android 7.0+
- ✅ iOS 11.0+
- ✅ Web (Chrome/Firefox/Safari)
- ✅ Windows 10+
- ✅ macOS 10.14+
- ✅ Linux (Ubuntu 18.04+)

## 版本兼容性

| 应用版本 | API 版本 | 兼容性 |
|:--------:|:--------:|:------:|
| 1.0.x    | 1.0.0    | ✅ 完全兼容 |
| 1.1.x    | 1.1.0    | ✅ 向后兼容 |
| 2.0.x    | 2.0.0    | ⚠️ 需要迁移 |

## 迁移指南

### 从 1.0.x 升级到 1.1.x

API 保持向后兼容，无需修改现有代码。

### 从 1.x 升级到 2.0.x

主要变更：
- `ValidationResult` 类新增 `entropyBits` 属性
- `Language` 枚举新增更多语言选项
- 错误处理机制优化

## 贡献指南

欢迎为 API 文档贡献内容：

1. Fork 项目仓库
2. 创建功能分支
3. 提交代码更改
4. 创建 Pull Request

## 更新日志

### v1.1.0 (即将发布)
- 新增批量验证 API
- 性能优化
- 新增更多语言支持

### v1.0.0 (当前版本)
- 基础验证功能
- 助记词生成
- 种子派生

## 许可证

API 文档基于 MIT 许可证开源。