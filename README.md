# Tokenizer Research

🔤 大语言模型 Tokenizer 技术对比研究

---

## 📖 项目简介

本项目整理了主流大语言模型的 Tokenizer 技术，对比分析不同分词算法的原理、特点和适用场景。

**涵盖内容**:
- BPE (Byte Pair Encoding)
- SentencePiece
- Unigram Language Model
- 各主流模型的 Tokenizer 实现

---

## 📚 核心文档

| 文档 | 内容 |
|------|------|
| `tokenizer_comparison.md` | Tokenizer 技术详细对比 |

---

## 🎯 研究范围

### 分词算法
- **BPE**: GPT 系列、RoBERTa 等
- **SentencePiece**: T5、LLaMA、ChatGLM 等
- **Unigram**: XLNet、ALBERT 等

### 对比维度
- 词表大小
- 多语言支持
- 处理速度
- 内存占用
- 特殊 token 设计

---

## 💡 关键发现

| 模型 | Tokenizer | 词表大小 | 特点 |
|------|-----------|----------|------|
| GPT-4 | BPE | 100K+ | 多语言优化 |
| LLaMA 2 | SentencePiece | 32K | 多语言平衡 |
| Qwen | BPE | 150K+ | 中文优化 |
| ChatGLM | SentencePiece | 65K | 中英双语 |

---

## 📖 阅读指南

1. 先读 `tokenizer_comparison.md` 了解整体对比
2. 深入研究特定算法的实现细节
3. 参考原始论文和官方文档

---

## 📄 许可证

MIT License
