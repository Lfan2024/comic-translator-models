# 漫译 · 离线日→中翻译模型（MarianMT int8）

供 App `com.manga.translator` 离线翻译段加载的 ONNX 模型资产。

## 文件清单

| 文件 | 大小 | SHA-256 | App 内回退名 |
|---|---|---|---|
| encoder_mt.onnx | 52,766,429 B | 945737ca8f9af0ff83ec232f3ea37b7a0945fdc6f252867c0c4f26748239360e | mt-encoder.bin |
| decoder_mt.onnx | 92,586,794 B | 6bec67dd6deb0549f2718238e0f66181cad0e48d61de5d7235c5bd7ee645fe57 | mt-decoder.bin |
| mt-vocab.json | 1,806,212 B | c85719669d5888c2ff300bf97c33168bc2e9e1821bbf1fa52f912eea07e69e58 | mt-vocab.bin |

原始模型：`suirenka/opus-mt-ja-zh`（MarianMT OPUS，日→中，77.9M 参数）；本机做 int8 动态量化（默认算子集）。

## 模型接口

- 编码器：`input_ids[B,S]`、`attention_mask[B,S]` → `last_hidden_state[B,S,512]`
- 解码器：`input_ids[B,T]`、`encoder_hidden_states[B,S,512]`、`encoder_attention_mask[B,S]` → `logits[B,T,65001]`
- 特殊符号：EOS=0、UNK=1、PAD/decoder_start=65000

## 加载方式

- 放到 App 内部 `filesDir/models/`，文件名优先认 `encoder_mt.onnx` / `decoder_mt.onnx` / `mt-vocab.json`，缺失时回退 `mt-encoder.bin` / `mt-decoder.bin` / `mt-vocab.bin`。
- 公网托管后，前端模型条目用 resolve 直链下载；无公网地址时可在 App 内「本地导入」逐个选择落盘。

## 质量说明

轻量离线兜底模型：日常完整句译文基本通顺；漫画口语、省略主语短句与短歧义句偶有退化或噪声，精翻请走在线 LLM。主机 30 句批量回归约六成通顺、约两成有瑕疵、约一成半崩坏（见验证记录）。

## 许可

沿用原始 MarianMT 模型许可（OPUS / Helsinki-NLP 系）；二次量化产物随模型原作许可发布，分发时请保留出处。
