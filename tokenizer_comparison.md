# 🔤 开源模型 Tokenizer 对比分析

## 环境说明
- **虚拟环境**: `bob` (位于 `/root/.openclaw/workspace/bob`)
- **已安装包**: transformers, datasets, tokenizers, numpy
- **镜像源**: https://hf-mirror.com (避免 Hugging Face 限流)

## 主要 Tokenizer 类型对比

### 1. **BPE (Byte Pair Encoding)**
| 模型 | 词汇表大小 | 特点 |
|------|-----------|------|
| **GPT-2** | 50,257 | 纯 BPE，字节级合并，英文友好 |
| **GPT-4 (cl100k)** | 100,256 | 更大的词表，多语言优化 |

**特点**: 从字符开始，逐步合并最常见的字节对

### 2. **Byte-level BPE**
| 模型 | 词汇表大小 | 特点 |
|------|-----------|------|
| **Llama-2** | 32,000 | SentencePiece 实现，<s>, </s> 特殊标记 |
| **Llama-3** | 128,256 | 更大的多语言词表，tiktoken 风格 |
| **Qwen2.5** | 151,643 | 针对中英文优化 |

**特点**: 直接在字节级别操作，无需 unk token 处理任何 Unicode 字符

### 3. **WordPiece**
| 模型 | 词汇表大小 | 特点 |
|------|-----------|------|
| **BERT** | 30,522 | [CLS], [SEP], [MASK], [PAD], [UNK] |
| **RoBERTa** | 50,265 | BPE 变体，<s>, </s>, <mask>, <pad> |

**特点**: 从词开始，逐步拆分成子词（与 BPE 方向相反）

### 4. **Unigram / SentencePiece**
| 模型 | 词汇表大小 | 特点 |
|------|-----------|------|
| **T5** | 32,100 | SentencePiece，<pad>, </s>, <unk> |
| **ChatGLM** | 65,024 | 中文优化，包含大量中文字符 |

**特点**: 从大量候选开始，逐步剪枝，适合亚洲语言

---

## 关键差异总结

### 特殊 Token 命名习惯
| Token | BERT | GPT | Llama | T5 |
|-------|------|-----|-------|-----|
| 句首 | [CLS] | 无 | <s> | 无 |
| 句尾 | [SEP] | 无 | </s> | </s> |
| 填充 | [PAD] | 无 | <pad> | <pad> |
| 掩码 | [MASK] | 无 | 无 | 无 |
| 未知 | [UNK] | 字节编码 | <unk> | <unk> |

### 编码效率对比（每字符 token 数）

| 语言 | GPT-2 | BERT | Llama-3 | T5 |
|------|-------|------|---------|-----|
| 英文 | 0.3-0.4 | 0.3-0.4 | 0.25-0.35 | 0.3-0.4 |
| 中文 | 2.0-3.0 | 2.0-3.0 | 0.8-1.2 | 1.5-2.0 |
| Emoji | 4-8 | 4-8 | 1-2 | 4-8 |

**结论**: Llama-3 和 Qwen 这类大词表模型对中文和 emoji 更友好

---

## 快速测试脚本

```bash
# 进入环境
cd /root/.openclaw/workspace
source bob/bin/activate

# 设置镜像
export HF_ENDPOINT=https://hf-mirror.com

# Python 交互式测试
python << 'PYEOF'
from transformers import AutoTokenizer

# GPT-2
tok_gpt2 = AutoTokenizer.from_pretrained("gpt2")
print("GPT-2 vocab size:", len(tok_gpt2))
print("'Hello world' →", tok_gpt2.encode("Hello world"))
print("'你好世界' →", tok_gpt2.encode("你好世界"))

# BERT  
tok_bert = AutoTokenizer.from_pretrained("bert-base-uncased")
print("\nBERT vocab size:", len(tok_bert))
print("'Hello world' →", tok_bert.encode("Hello world"))
print("'你好世界' →", tok_bert.encode("你好世界"))
PYEOF
```

---

## 文件位置

- **虚拟环境**: `/root/.openclaw/workspace/bob`
- **对比脚本**: `/root/.openclaw/workspace/compare_tokenizers.py`
- **本笔记**: `/root/.openclaw/workspace/tokenizer_comparison.md`
