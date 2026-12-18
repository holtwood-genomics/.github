# Holtwood Genomics

高性能生物信息学系统软件与中文知识库。

这里的项目主要围绕 FASTQ 压缩、序列处理与比对、宏基因组分析，以及面向中文读者的生物信息学知识整理。部分工具同时保留 C++ 与 Rust 实现，用来比较不同的性能、安全和维护取舍。

> **维护模式**：生物信息项目目前只维护正确性、构建、安全和文档问题，不再持续新增主线功能。当前系统方向见 [holtwood-systems](https://github.com/holtwood-systems)。

## 项目

### FASTQ 压缩

| 项目 | 语言 | 说明 |
|---|---|---|
| [fq-compressor](https://github.com/holtwood-genomics/fq-compressor) | C++23 | 顺序流式 FASTQ 压缩归档，强调内存有界和完整性校验 |
| [fq-compressor-rust](https://github.com/holtwood-genomics/fq-compressor-rust) | Rust | 块索引 `.fqc` 归档实现，支持查看、校验和范围提取 |

两个项目都叫 `fqc`，也都使用 `.fqc` 后缀，但归档格式不同，**不能互相解码**。使用前先确认实际调用的是哪一个二进制。

### FASTQ 处理与比对

| 项目 | 语言 | 说明 |
|---|---|---|
| [fastq-tools](https://github.com/holtwood-genomics/fastq-tools) | C++23 | FASTQ 统计、过滤和修剪工具，使用并行流水线 |
| [minibwa-rust](https://github.com/holtwood-genomics/minibwa-rust) | Rust | [lh3/minibwa](https://github.com/lh3/minibwa) 的纯 Rust 移植，索引与 C 版字节兼容 |
| [bwa-rust](https://github.com/holtwood-genomics/bwa-rust) | Rust | BWA-MEM 风格比对器的早期实现；功能开发已由 minibwa-rust 承接 |

### 分析流程与知识库

| 项目 | 说明 |
|---|---|
| [micos-2024](https://github.com/holtwood-genomics/micos-2024) | 宏基因组分析流程：质控、物种分类、多样性、功能注释和 HTML 报告 |
| [wiki-bioinfo](https://github.com/holtwood-genomics/wiki-bioinfo) | 面向中文社区的生物信息学知识库 |
| [awesome-bioinfo-algorithms](https://github.com/holtwood-genomics/awesome-bioinfo-algorithms) | 生物信息学算法列表，附复杂度、分类和维护工具 |

## 工程原则

- 内存上限在设计阶段确定，不靠事后压测碰运气。
- 性能数据会记录测试环境和数据口径，不把单次截图当结论。
- 输入损坏、校验失败或资源超限时直接报错，不静默产出错误结果。

## 参与

维护期内优先接受正确性、构建、安全和文档修复，不承诺新功能。

- 各仓库优先看自己的 `CONTRIBUTING.md`；没有时参考组织级[贡献指南](https://github.com/holtwood-genomics/.github/blob/master/CONTRIBUTING.md)。
- 安全问题请使用私有漏洞上报，见[安全策略](https://github.com/holtwood-genomics/.github/blob/master/SECURITY.md)。
- 其他问题见[支持指南](https://github.com/holtwood-genomics/.github/blob/master/SUPPORT.md)。

维护者：[holtwood](https://github.com/holtwood) · 当前方向：[holtwood-systems](https://github.com/holtwood-systems)
