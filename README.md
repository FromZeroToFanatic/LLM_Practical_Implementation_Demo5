# 大模型训练实战

## 学习资料

---

### 【入门】零基础微调教程

- [理论学习（第5章）](https://intro-llm.github.io/chapter/LLM-TAP-v2.pdf)

---

### 【进阶】微调原理和技术框架

- [微调框架1：HuggingFace PEFT](https://github.com/huggingface/peft)  
- [微调框架2：LLaMA Factory](https://github.com/hiyouga/LLaMA-Factory)  
- [原理视频讲解](https://www.bilibili.com/video/BV1Xu4y1k7Ls/)  
- [配套代码](https://github.com/zyds/transformers-code/tree/master/03-PEFT)  
- [PEFT 实操](https://github.com/datawhalechina/self-llm/blob/master/examples/Chat-%E5%AC%9B%E5%AC%9B/readme.md)  
- [LoRA from Scratch 讲解](https://zhuanlan.zhihu.com/p/702419731)  
- [LLaMA-Factory 实操](https://github.com/golfxiao/anti_fraud_sft/tree/master?tab=readme-ov-file)

---

### 【实战】大模型Post-Training微调实战

- [实战1：命名实体识别微调](https://github.com/Zeyi-Lin/LLM-Finetune)  
- [实战2：GRPO 强化学习微调](https://github.com/QunBB/DeepLearning/tree/main/llms/train)

---

## 实战🧠

### 【数据集说明】

- 该数据集主要是中医药领域相关的数据集，可用于命名实体识别等自然语言处理任务；划分训练集、验证集和测试集共约6000条标注数据。命名实体识别可以作为一项独立的信息抽取任务，在许多语言处理技术大型应用系统中扮演了关键的角色，如信息检索、自动文本摘要、问答系统、机器翻译等。
- 数据集链接：[点击下载](https://pan.quark.cn/s/4e6d43b3812f)  
- 提取码：******（🌟=领取）
- 
---

### 【任务要求】

1. 设计合适的 **SFT 微调数据格式**，并完成数据处理。  
2. 基座模型选用 **Qwen2.5-7B**。  
3. 采用 **LoRA 或 QLoRA** 微调方案。  
4. 模型评估指标为 **词级 F1 Score**（非单字），并输出各实体类别的 F1 Score。

---

## 如有侵权，联系必删，仅用于学习用途，不做任何商业用途。
