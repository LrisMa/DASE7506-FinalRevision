# LLM、VLM 与 Agent 面试问答：中英对照

> 本文按原参考文档的题号整理。每题包含中文问题、简明英文问题、中文要点和简单英文回答。开放式经历题请替换为自己的真实经历。

## 1. LLM

### 1.1 自注意力与 RNN
**中文问题：** Transformer 的自注意力如何工作？为什么它比 RNN 更适合处理长序列？

**English Question:** How does self-attention work in a Transformer? Why is it often better than an RNN for long sequences?

**中文回答：** 自注意力把每个 token 映射为 Q、K、V。模型用 Q 和 K 的相似度计算注意力权重，再对 V 加权求和。它能并行处理序列，任意两个位置可以直接交互；RNN 必须按顺序处理，长距离信息更难传递。不过，标准注意力的计算和内存开销会随序列长度快速增加。

**Simple English Answer:** Self-attention turns each token into a Query, Key, and Value. It compares Queries with Keys, then uses the scores to combine the Values. It can process tokens in parallel, and distant tokens can interact directly. An RNN reads tokens one by one, so long-range information is harder to keep. Standard attention can still use a lot of memory for long inputs.

### 1.2 位置编码
**中文问题：** 什么是位置编码？为什么 Transformer 需要它？请列举至少两种实现方式。

**English Question:** What is positional encoding? Why does a Transformer need it? Name at least two methods.

**中文回答：** 自注意力本身不理解 token 的先后顺序，因此需要把位置信息加入模型。常见方法有正弦/余弦绝对位置编码、可学习绝对位置编码，以及 RoPE 等相对位置方法。正弦编码不增加训练参数；可学习编码灵活，但通常受训练长度限制。

**Simple English Answer:** Self-attention does not know the order of tokens by itself. Positional encoding adds this information. Common methods include sinusoidal encoding, learned absolute encoding, and RoPE. Sinusoidal encoding has no learned position parameters. Learned encoding is flexible, but it may not work well beyond its trained length.

### 1.3 RoPE
**中文问题：** 请介绍 RoPE，并比较它和绝对位置编码的优缺点。

**English Question:** What is RoPE? What are its advantages and disadvantages compared with absolute position encoding?

**中文回答：** RoPE 根据 token 的位置旋转 Query 和 Key 向量，使注意力分数能够反映相对距离。它不需要额外学习的位置参数，适用于许多长上下文模型。缺点是数学原理较抽象，长长度外推也不一定自动可靠，通常还需要合适的训练或扩展方法。

**Simple English Answer:** RoPE rotates Query and Key vectors according to token positions. This helps attention represent the relative distance between tokens. It adds no learned position parameters and is widely used in long-context models. Its math is less simple, and handling much longer inputs may still need extra methods.

### 1.4 MHA、MQA 与 GQA
**中文问题：** MHA、MQA 和 GQA 有什么区别？

**English Question:** What are the differences between MHA, MQA, and GQA?

**中文回答：** MHA 为每个注意力头分别使用 Q、K、V，表达能力强，但 KV Cache 大。MQA 让所有 Q 头共享一组 K、V，缓存更小、推理更快，但质量可能下降。GQA 让一组 Q 头共享一组 K、V，在速度、显存和效果之间折中。

**Simple English Answer:** MHA gives every attention head its own Query, Key, and Value. It is expressive but needs a large KV cache. MQA shares one Key and Value across all Query heads, so decoding uses less memory, but quality may drop. GQA shares Keys and Values within groups and offers a middle ground.

### 1.6 Scaling Laws
**中文问题：** 什么是 Scaling Laws？它揭示了模型性能、计算量和数据量之间什么关系？这对研发有什么指导意义？

**English Question:** What are scaling laws? What do they tell us about model quality, compute, and data, and how do they guide development?

**中文回答：** Scaling Laws 描述模型损失如何随参数量、训练数据量和计算量变化。一般来说，增加模型、数据和计算可以改善性能，但收益会递减。研发时应在模型规模、数据质量和训练预算之间合理分配资源，而不是只扩大参数量。

**Simple English Answer:** Scaling laws describe how model loss changes as we increase model size, data, and compute. More resources usually improve performance, but the gains become smaller. They help teams balance model size, data quality, and training cost instead of only making the model larger.

### 1.7 解码策略
**中文问题：** 请解释 Greedy Search、Beam Search、Top-K Sampling 和 Top-P Sampling 的原理与优缺点。

**English Question:** Explain Greedy Search, Beam Search, Top-K sampling, and Top-P sampling. What are their strengths and weaknesses?

**中文回答：** Greedy 每步选概率最高的 token，快但容易重复。Beam Search 同时保留多个候选，适合部分确定性任务，但计算较贵且文本可能平淡。Top-K 只从概率最高的 K 个 token 中抽样；Top-P 从累计概率达到阈值的候选中抽样。两种采样更灵活，但结果有随机性。

**Simple English Answer:** Greedy Search picks the most likely token each time. It is fast but may repeat itself. Beam Search keeps several candidate sequences, but costs more and can produce dull text. Top-K samples from the K most likely tokens. Top-P samples from the smallest set whose total probability reaches a threshold. Sampling is more varied but less predictable.

### 1.8 词元化、BPE 与 WordPiece
**中文问题：** 什么是词元化？请比较 BPE 和 WordPiece。

**English Question:** What is tokenization? How are BPE and WordPiece different?

**中文回答：** 词元化把文本切分为模型可处理的 token。BPE 反复合并语料中常见的相邻符号对；WordPiece 选择能提升语料似然的子词合并方式。两者都能处理词表之外的新词并控制词表规模，但具体切分结果和训练目标不同。

**Simple English Answer:** Tokenization splits text into units a model can process. BPE repeatedly joins frequent neighboring symbol pairs. WordPiece chooses joins that improve the likelihood of the training text. Both keep the vocabulary manageable and can represent unseen words as smaller parts, but their training rules differ.

### 1.9 NLP 与 LLM
**中文问题：** NLP 和 LLM 最大的区别是什么？它们有哪些共同点和不同点？

**English Question:** What is the main difference between NLP and LLMs? What do they have in common?

**中文回答：** NLP 是研究和处理人类语言的领域，包含规则方法、传统机器学习和神经网络等。LLM 是其中一种基于大规模数据训练的模型。两者都处理语言任务；LLM 通常更通用，能通过提示完成多种任务，但成本较高，也可能产生不准确内容。

**Simple English Answer:** NLP is a field that studies how computers work with human language. It includes rules, traditional machine learning, and neural networks. An LLM is one kind of language model trained on large amounts of data. LLMs can handle many tasks, but they can be costly and may produce wrong information.

### 1.10 L1 与 L2 正则化
**中文问题：** L1 和 L2 正则化是什么？分别适合什么场景？

**English Question:** What are L1 and L2 regularization, and when are they useful?

**中文回答：** L1 在损失中加入权重绝对值之和，常使部分权重变为零，因此可用于稀疏化和特征选择。L2 加入权重平方和，倾向于让权重较小且平滑，常用于降低过拟合。选择取决于是否需要稀疏模型及具体任务表现。

**Simple English Answer:** L1 adds the sum of absolute weights to the loss. It can make some weights zero, so it is useful for sparse models and feature selection. L2 adds the sum of squared weights. It keeps weights small and often helps reduce overfitting. The best choice depends on the task.

### 1.11 涌现能力
**中文问题：** 如何理解大模型的“涌现能力”？它通常在模型多大时出现？

**English Question:** What does “emergent ability” mean in large models? At what model size does it appear?

**中文回答：** 涌现能力通常指某些任务表现随规模增加而显著改善，较小模型看起来不会、较大模型却能完成。它没有适用于所有任务的固定规模门槛；观察结果也受任务设计、指标和评测方式影响，因此不应把它理解为神秘或必然的现象。

**Simple English Answer:** An emergent ability is a skill that seems to appear when a model becomes larger. There is no single size at which it always happens. The result depends on the task and how it is measured. It is better to study the measurements than to treat emergence as magic.

### 1.12 激活函数
**中文问题：** LLM 常用哪些激活函数？为什么使用它们？

**English Question:** Which activation functions are common in LLMs, and why are they used?

**中文回答：** 常见函数包括 GELU、ReLU、SiLU/Swish，以及带门控结构的 SwiGLU。激活函数提供非线性，使网络能表示复杂关系。SiLU 和 SwiGLU 在许多 Transformer 中训练效果良好；具体选择要看模型结构、计算成本和实验结果。

**Simple English Answer:** Common choices include GELU, ReLU, SiLU/Swish, and the gated function SwiGLU. Activations add non-linearity, so the model can learn complex patterns. SiLU and SwiGLU work well in many Transformers. The final choice depends on the model design and experiments.

### 1.13 混合专家模型 MoE
**中文问题：** MoE 如何在不显著增加推理成本的情况下扩大参数规模？

**English Question:** How can a Mixture-of-Experts model grow in parameter count without greatly increasing inference cost?

**中文回答：** MoE 把网络中的部分层替换为多个专家子网络，并用路由器为每个 token 选择少数专家。模型总参数量可以很大，但每个 token 只激活一小部分参数，因此计算量增长较慢。挑战包括负载均衡、通信开销和训练稳定性。

**Simple English Answer:** An MoE model has many expert networks and a router. For each token, the router selects only a few experts. The model can have many total parameters while using only part of them for each token. Main challenges include balanced expert use, communication cost, and stable training.

### 1.14 训练超大模型的挑战
**中文问题：** 训练百亿或千亿参数模型时，主要的工程和算法挑战是什么？

**English Question:** What are the main engineering and algorithm challenges when training very large language models?

**中文回答：** 主要挑战有显存不足、设备间通信、数据质量和吞吐、训练不稳定、故障恢复及成本控制。常用数据并行、张量并行、流水线并行和混合精度等方法。还要监控损失、梯度、硬件状态，并保存检查点以便故障后恢复。

**Simple English Answer:** Key challenges include limited memory, communication between devices, data quality, unstable training, failures, and cost. Teams use data, tensor, and pipeline parallelism, as well as mixed precision. They also monitor training and save checkpoints so work can resume after a failure.

### 1.15 开源框架与模型创新
**中文问题：** 你了解哪些开源框架？读过 Qwen 或 DeepSeek 的论文吗？其中有哪些创新？

**English Question:** Which open-source frameworks do you know? Have you studied Qwen or DeepSeek papers, and what ideas did you find important?

**中文回答：** 示例回答：我用过 [填写框架，如 Transformers、PyTorch 或 vLLM]。我读过 [填写具体模型和论文]，关注其模型结构、训练数据、推理效率和评测设计。介绍创新时应引用自己确实读过的论文，并说明方法解决了什么问题、有哪些实验依据。

**Simple English Answer:** Sample: I have used [name the tools you really used, such as Transformers, PyTorch, or vLLM]. I studied [name a paper or model]. I focused on its architecture, data, inference speed, and evaluation. I would explain what problem an idea solves and what evidence the paper provides.

### 1.16 前沿论文
**中文问题：** 最近读过哪些 LLM 前沿论文？请说明方法、解决的问题和实验对比。

**English Question:** Which recent LLM papers have you read? What problem did each paper address, what method did it propose, and how was it evaluated?

**中文回答：** 示例回答：选择一篇自己读过的论文，按“问题—方法—实验—局限”介绍。说明基线模型和数据集，报告论文实际展示的结果，并指出一个限制。不要只背论文标题，也不要把未验证的结论说成事实。

**Simple English Answer:** Sample: Choose a paper you have read. Explain the problem, the method, the experiments, and one limitation. Name the baselines and datasets, and report only results shown in the paper. Do not rely on the title alone or claim results you have not checked.

## 2. VLM

### 2.1 多模态对齐与融合
**中文问题：** VLM 如何对齐并融合视觉和语言信息？核心挑战是什么？

**English Question:** How do VLMs align and combine image and text information? What are the main challenges?

**中文回答：** VLM 需要把图像特征和文字特征映射到可交互的表示空间。常见设计包括视觉编码器、连接器（如投影层）和语言模型。难点包括模态表示差异、细粒度对齐、数据质量、计算成本，以及避免模型忽略其中一种模态。

**Simple English Answer:** A VLM must make image and text features work together. A common design uses a vision encoder, a connector such as a projection layer, and a language model. Challenges include different feature formats, fine-grained alignment, data quality, high compute cost, and making sure the model uses both inputs.

### 2.2 CLIP
**中文问题：** CLIP 如何通过对比学习连接图像和文本？

**English Question:** How does CLIP connect images and text with contrastive learning?

**中文回答：** CLIP 分别用图像编码器和文本编码器得到向量。训练时，匹配的图文对作为正样本，不匹配的对作为负样本；模型提高正样本相似度并降低负样本相似度。训练后可用文本和图像向量相似度完成零样本分类或检索。

**Simple English Answer:** CLIP uses one encoder for images and another for text. During training, a matching image-text pair is a positive pair; other pairs are negatives. The model learns to bring matching vectors closer and non-matching vectors farther apart. This supports text-image search and zero-shot classification.

### 2.3 连接视觉编码器和 LLM
**中文问题：** LLaVA 或 MiniGPT-4 如何把预训练视觉编码器接到大语言模型上？

**English Question:** How do models such as LLaVA connect a pre-trained vision encoder to an LLM?

**中文回答：** 视觉编码器先把图片转换为特征，连接器把特征映射到 LLM 的嵌入空间，再与文本指令一起输入 LLM。训练通常先学习视觉到语言的对齐，再用图文指令数据进行微调，使模型能按指令回答视觉问题。

**Simple English Answer:** The vision encoder turns an image into features. A connector maps them into the LLM's input space. The LLM then receives these features with the text prompt. Training first aligns image and language features, then uses instruction data to teach the model to answer image questions.

### 2.4 视觉指令微调
**中文问题：** 什么是视觉指令微调？为什么它对 VLM 的对话和指令遵循很重要？

**English Question:** What is visual instruction tuning, and why does it help a VLM follow instructions and hold a conversation?

**中文回答：** 视觉指令微调使用“图像 + 用户指令 + 理想回答”样本训练模型。它让模型学会把视觉内容与自然语言请求联系起来，并按对话格式作答。数据覆盖面和标注质量会直接影响模型的能力与偏差。

**Simple English Answer:** Visual instruction tuning trains on examples containing an image, an instruction, and a good answer. It teaches the model to connect visual content with user requests and reply in a conversational way. The quality and range of the examples matter.

### 2.5 视频理解
**中文问题：** 相比静态图片，VLM 处理视频还要解决哪些问题？

**English Question:** What extra problems must a VLM solve when it works with video instead of still images?

**中文回答：** 视频包含时间顺序和大量帧。模型需要抽取关键帧或压缩时序信息，理解动作变化、事件顺序和跨帧关系，同时控制上下文长度与计算成本。还需处理音视频同步、不同帧率和长视频中的重要片段定位。

**Simple English Answer:** Video has many frames and a time order. A model must select or compress frames and understand actions, event order, and changes over time. It must also control memory and compute, and may need to align audio with video and find important moments in long clips.

### 2.6 Grounding
**中文问题：** VLM 中的 Grounding 是什么？如何评估文字是否准确对应图像区域？

**English Question:** What does grounding mean in VLMs? How can we test whether text points to the correct image region?

**中文回答：** Grounding 是把文字中的实体或描述对应到图像中的具体位置。可让模型输出边界框或分割区域，再与人工标注比较，使用 IoU、准确率或召回率等指标。评测还应检查实体识别和定位是否同时正确。

**Simple English Answer:** Grounding links a phrase to a specific place in an image. The model can return a box or a mask, which is compared with human labels using measures such as IoU, precision, and recall. A good test checks both the object name and its location.

### 2.8 高分辨率图像
**中文问题：** VLM 如何处理高分辨率图像？会带来什么挑战？

**English Question:** How can a VLM handle high-resolution images, and what challenges does this create?

**中文回答：** 常见方法包括缩放、切成多个 patch 或局部区域，再汇总特征。高分辨率能保留细节，但会增加视觉 token、显存和推理时间。模型设计需要在全局布局与局部细节之间权衡，并避免切块后丢失区域关系。

**Simple English Answer:** A model may resize a high-resolution image, split it into patches, or process local crops and combine their features. Higher resolution preserves detail but increases token count, memory use, and latency. The model must keep both local details and the overall image layout.

### 2.9 VLM 幻觉
**中文问题：** VLM 的幻觉和纯文本 LLM 有何不同？请举例。

**English Question:** How is hallucination in a VLM different from hallucination in a text-only LLM? Give an example.

**中文回答：** VLM 除了编造文字事实，还可能看错图像内容、属性、数量或位置。例如图片中只有两只狗，模型却说有三只；或把背景中的物体说成主体。可通过高质量数据、视觉定位、拒答机制和图像事实核验来减轻。

**Simple English Answer:** A VLM can invent text, but it can also misread an image. For example, it may say there are three dogs when the image shows two, or describe a background object as the main subject. Better data, visual grounding, careful refusal, and image-based checks can help.

### 2.10 VLM 应用
**中文问题：** 除了图片描述和 VQA，VLM 还有哪些有潜力的应用？

**English Question:** Besides image captioning and visual question answering, what promising uses do VLMs have?

**中文回答：** 应用包括文档和图表理解、视觉搜索、医学影像辅助、工业质检、机器人感知、视频摘要、无障碍场景描述和多模态内容审核。高风险场景需要专业人员复核，并评估隐私、偏差和错误成本。

**Simple English Answer:** VLMs can help with document and chart reading, visual search, medical image support, quality inspection, robotics, video summaries, accessibility, and content review. High-risk uses need human review and careful checks for privacy, bias, and the cost of mistakes.

### 2.11 VLM 微调经历
**中文问题：** 你做过 VLM 微调吗？用了什么模型？

**English Question:** Have you fine-tuned a VLM? Which model did you use?

**中文回答：** 示例模板：我用 [模型] 在 [数据集/任务] 上进行了 [全量微调或 LoRA 等方法]。我负责 [具体工作]，用 [指标] 评估，并观察到 [真实结果]。主要困难是 [问题]，我通过 [处理方式] 应对。没有相关经历时应如实说明，并介绍计划如何开展。

**Simple English Answer:** Sample: I fine-tuned [model] for [task] using [full fine-tuning or LoRA] on [data]. I handled [your work] and evaluated it with [metrics]. The result was [real result]. The main challenge was [issue], and I addressed it by [action]. Be honest if you have no such experience.

## 3. RLHF

### 3.1 RLHF 与 SFT
**中文问题：** RLHF 相比 SFT 要解决什么问题？为什么 SFT 不足以实现对齐？

**English Question:** What does RLHF add beyond SFT? Why is SFT alone not enough for alignment?

**中文回答：** SFT 让模型模仿示范答案，但示范不可能覆盖所有情境，也不直接表达多个回答之间的偏好。RLHF 利用人类偏好训练奖励模型，再优化模型，使回答更符合有用、诚实和安全等目标。奖励模型本身也可能有偏差。

**Simple English Answer:** SFT teaches a model to copy example answers, but examples cannot cover every case or show all user preferences. RLHF learns preferences from comparisons and uses them to improve the model. The goal is to make answers more helpful, honest, and safe. The reward model can still be biased.

### 3.2 经典 RLHF 三阶段
**中文问题：** 经典 RLHF 的三个阶段分别是什么？每阶段的输入、输出和目标是什么？

**English Question:** What are the three classic stages of RLHF, and what does each stage take in and produce?

**中文回答：** 第一阶段用示范数据做 SFT，得到初始策略模型。第二阶段收集偏好比较，训练奖励模型预测人类更喜欢哪个回答。第三阶段用 PPO 等方法优化策略，使奖励提高，同时用 KL 惩罚限制模型偏离参考模型太远。

**Simple English Answer:** First, supervised fine-tuning uses example answers to create an initial model. Second, a reward model learns from human comparisons of answers. Third, a method such as PPO improves the model's reward while a KL penalty keeps it from moving too far from the reference model.

### 3.3 成对偏好数据
**中文问题：** 为什么用成对比较而不是直接给回答打绝对分？它有什么优缺点？

**English Question:** Why compare two answers instead of giving each one an absolute score? What are the pros and cons?

**中文回答：** 人更容易稳定地判断两个回答哪个更好，成对比较能减少不同标注者的打分尺度差异。缺点是比较成本较高，偏好可能不一致，也难以表达多个质量维度；数据需覆盖不同类型并进行标注质量检查。

**Simple English Answer:** People often find it easier to choose the better of two answers than to assign an exact score. Pairwise labels reduce differences in personal scoring scales. However, comparisons take time, preferences can conflict, and one choice may not show all quality dimensions.

### 3.4 奖励模型与 Bradley-Terry
**中文问题：** 奖励模型通常如何设计？它和最终 LLM 有什么关系？常用什么损失？

**English Question:** How is a reward model designed, how is it related to the final LLM, and what loss is commonly used?

**中文回答：** 奖励模型通常从预训练语言模型初始化，输入提示和回答后输出一个标量分数。它可与策略模型同源，但训练目标不同。Bradley-Terry 假设回答 A 胜过 B 的概率为 sigmoid(rA-rB)，据此用成对偏好构造交叉熵损失。

**Simple English Answer:** A reward model often starts from a pre-trained language model and gives a prompt-answer pair one score. It may share a base with the policy model, but it has a different training goal. In Bradley-Terry, the chance that answer A beats B is sigmoid of the difference between their scores. This gives a pairwise classification loss.

### 3.5 PPO 与 KL 惩罚
**中文问题：** 为什么 RLHF 常用 PPO，而不是 REINFORCE 或 Q-learning？KL 惩罚有什么作用？

**English Question:** Why is PPO often used in RLHF instead of REINFORCE or Q-learning? What does the KL penalty do?

**中文回答：** PPO 通过限制新旧策略概率比的变化来控制更新幅度，通常比基础策略梯度更稳定，也适合连续策略优化。Q-learning 的价值学习方式不容易直接适配大型语言模型的生成策略。KL 惩罚限制策略偏离参考模型，降低语言质量退化和奖励投机风险。

**Simple English Answer:** PPO limits how much the new policy changes in one update, which often makes training more stable than basic policy gradients. Q-learning is less natural for directly optimizing a language model's token policy. The KL penalty keeps the model close to a reference model and helps protect response quality.

### 3.6 KL 系数 β
**中文问题：** PPO 中 KL 系数 β 太大或太小会怎样？如何调整？

**English Question:** What happens if the KL coefficient β is too high or too low, and how would you tune it?

**中文回答：** β 太大时模型几乎不变，奖励提升有限；太小时模型可能过度偏离参考模型，出现语言质量下降或奖励作弊。可监控 KL、奖励、人工偏好和生成质量，在小规模实验中逐步调节，并使用动态 β 控制目标 KL 范围。

**Simple English Answer:** If β is too high, the model changes very little and gains little reward. If it is too low, the model may drift, lose quality, or exploit the reward. Track KL, reward, human preferences, and output quality. Tune β in small experiments, or adjust it to keep KL near a target.

### 3.7 奖励作弊
**中文问题：** 什么是奖励作弊？请举例并说明缓解方法。

**English Question:** What is reward hacking? Give an example and ways to reduce it.

**中文回答：** 奖励作弊是模型找到获得高分但没有真正满足目标的捷径。例如奖励模型偏爱冗长回答，模型便不断重复内容。缓解方法包括改进偏好数据和奖励模型、加入多维评估、限制优化强度、定期人工审查，并对抗性测试奖励漏洞。

**Simple English Answer:** Reward hacking happens when a model finds a shortcut to get a high score without meeting the real goal. For example, if a reward model likes long answers, the model may repeat itself. Better preference data, multiple checks, limited optimization, human review, and adversarial tests can reduce this problem.

### 3.9 离线高分但上线变差
**中文问题：** RLHF 模型离线奖励高，但上线回答模式化、奉承且缺少信息量，可能是什么原因？如何分析？

**English Question:** A model scores well offline but gives repetitive, flattering, and unhelpful answers online. Why might this happen, and how would you investigate?

**中文回答：** 可能是奖励模型过拟合、训练分布与真实请求不同、KL 约束不足，或离线指标不能代表用户体验。应抽查真实对话，分析偏好和反馈分布，比较基线与新模型，检查奖励模型漏洞，并按用户有用性、准确性和多样性做人工评估。

**Simple English Answer:** The reward model may be overfit, real requests may differ from training data, or offline scores may not match user needs. Review real conversations, compare the new model with a baseline, inspect reward-model failures, and ask people to rate usefulness, accuracy, and variety.

### 3.10 GRPO 与 PPO
**中文问题：** 什么是 DeepSeek 的 GRPO？它和 PPO 有什么主要区别、优点和缺点？

**English Question:** What is GRPO, and how does it differ from PPO? What are its strengths and weaknesses?

**中文回答：** GRPO 为同一问题生成一组答案，并根据组内相对奖励计算优势，通常不使用 PPO 中单独的价值模型，因此可节省显存。它适合可验证奖励任务，但需要多次采样，结果受奖励设计和组内样本质量影响。

**Simple English Answer:** GRPO samples several answers for one prompt and compares their rewards within the group. It often avoids a separate value model, which can save memory. It can work well when answers have verifiable rewards, but it needs multiple samples and depends on good reward design.

### 3.11 GSPO 与 DAPO
**中文问题：** GSPO 和 DAPO 是什么？它们与 GRPO 有什么区别？

**English Question:** What are GSPO and DAPO, and how do they differ from GRPO?

**中文回答：** 它们都是对组相对策略优化及大规模 RL 训练的改进方向。GSPO 侧重以序列级重要性比率稳定训练；DAPO 提出多项训练改进，如动态采样、非对称裁剪和优化 token 级目标。回答时应结合具体论文版本说明，不要把不同实现混为一谈。

**Simple English Answer:** They are methods that build on group-based policy optimization. GSPO uses sequence-level importance ratios to improve stability. DAPO combines changes such as dynamic sampling, asymmetric clipping, and token-level objectives. Their exact details depend on the paper version, so explain the specific paper you have read.

### 3.12 信用分配与奖励粒度
**中文问题：** 如何解决信用分配问题？Token 级奖励和序列级奖励有什么区别？

**English Question:** How can we handle credit assignment? How are token-level and sequence-level rewards different?

**中文回答：** 信用分配要判断哪些生成动作导致最终结果。序列级奖励简单，但难以定位具体有用或有害的 token；token 级奖励更细，可提供局部反馈，但标注和估计更难，也可能造成噪声。可结合过程奖励、结果奖励和验证器，并检查奖励是否可靠。

**Simple English Answer:** Credit assignment asks which actions caused the final result. A sequence-level reward is simple but does not show which tokens helped. Token-level rewards give more detail but are harder to label and may be noisy. Process rewards, outcome rewards, and reliable verifiers can be combined.

### 3.13 RLAIF
**中文问题：** 什么是 RLAIF？它的潜力和风险是什么？

**English Question:** What is RLAIF? What are its benefits and risks?

**中文回答：** RLAIF 使用 AI 模型生成偏好或评价，代替或补充人工反馈。它成本较低、易扩展、可快速迭代；风险包括教师模型偏差被放大、模型间偏好趋同、评价被操纵以及错误标签累积。应使用人工抽查、多模型或规则验证，并监控偏差。

**Simple English Answer:** RLAIF uses AI feedback instead of, or alongside, human feedback. It can be cheaper, faster, and easier to scale. But it may copy the teacher model's bias, produce similar preferences, or create incorrect labels. Human checks, independent models, rules, and bias monitoring can reduce these risks.

## 4. Agent

### 4.1 Agent 定义与组件
**中文问题：** 如何定义基于 LLM 的 Agent？它通常由哪些核心组件构成？

**English Question:** How would you define an LLM-based agent, and what are its main components?

**中文回答：** Agent 使用模型根据目标观察环境、决定下一步并采取行动。常见组件包括模型、指令或目标、规划器、记忆、工具接口、执行循环和安全控制。Agent 会根据行动结果继续观察和调整，而不只是一次性生成文本。

**Simple English Answer:** An LLM-based agent uses a model to observe, decide, and act toward a goal. Common parts include a model, instructions, a planner, memory, tools, an execution loop, and safety checks. It uses results from actions to decide what to do next.

### 4.2 ReAct
**中文问题：** ReAct 如何把推理和行动结合起来完成复杂任务？

**English Question:** How does ReAct combine reasoning and actions to solve complex tasks?

**中文回答：** ReAct 在循环中交替进行思考、行动和观察：模型根据当前信息决定调用工具，读取工具结果，再据此继续。它能利用外部信息并修正计划，但需要限制工具权限、校验输入输出，并防止无限循环或不安全行动。

**Simple English Answer:** ReAct alternates between reasoning, taking an action, and observing the result. The model may call a tool, read its result, and then choose the next step. This helps it use outside information, but tools need permission limits and the loop needs safeguards.

### 4.3 规划方法
**中文问题：** 有哪些方法可以增强 LLM 的规划能力？例如 CoT、ToT、GoT。

**English Question:** What methods can help an LLM plan, such as CoT, ToT, or GoT?

**中文回答：** CoT 把问题拆成连续步骤；ToT 探索并评估多条思路；GoT 用图结构连接多个中间想法。还可使用任务分解、搜索、规划器和外部验证器。复杂方法可能增加成本，不保证正确，因此应按任务需要选择并验证计划。

**Simple English Answer:** Chain of Thought breaks a problem into steps. Tree of Thoughts explores several possible paths. Graph of Thoughts connects ideas in a graph. Task decomposition, search, planners, and external checks can also help. These methods cost more and do not guarantee correctness, so test the plan.

### 4.4 Agent 记忆
**中文问题：** 如何设计 Agent 的短期和长期记忆？可用哪些工具或技术？

**English Question:** How would you design short-term and long-term memory for an agent? What tools could it use?

**中文回答：** 短期记忆保存当前任务上下文，可用对话历史和摘要；长期记忆保存经过筛选的事实、偏好或经验，可存入数据库或向量库并按需检索。应设置过期、更新、删除和访问权限，避免保存不必要的敏感信息或错误记忆。

**Simple English Answer:** Short-term memory keeps the current task context, often as conversation history or a summary. Long-term memory stores selected facts or preferences in a database or vector store for later search. Add rules for expiry, updates, deletion, and access, and avoid storing sensitive or unreliable data.

### 4.5 Tool Use 与 Function Calling
**中文问题：** LLM 如何学会调用外部 API 或工具？请从 Function Calling 角度说明。

**English Question:** How does an LLM call external APIs or tools through function calling?

**中文回答：** 开发者向模型提供工具名称、用途和参数 schema。模型根据请求选择工具并生成结构化参数；应用校验参数后执行函数，再把结果交回模型生成答复。工具调用不是模型直接执行代码，必须做权限控制、输入校验、超时和错误处理。

**Simple English Answer:** The developer gives the model tool names, descriptions, and parameter schemas. The model selects a tool and returns structured arguments. The application validates them, runs the function, and sends the result back to the model. The application must enforce permissions and handle errors safely.

### 4.6 LangChain 与 LlamaIndex
**中文问题：** 比较 LangChain 和 LlamaIndex 的核心应用场景。

**English Question:** Compare the main use cases of LangChain and LlamaIndex.

**中文回答：** LangChain 提供构建 LLM 应用和 Agent 工作流的通用组件，适合组合模型、工具和流程。LlamaIndex 更侧重连接、索引和检索私有数据，常用于 RAG。两者能力有重叠，应根据数据接入、工作流、集成需求和维护成本选择。

**Simple English Answer:** LangChain offers general components for LLM apps and agent workflows, including models and tools. LlamaIndex focuses more on connecting, indexing, and retrieving private data, often for RAG. Their features overlap, so choose based on your data, workflow, integrations, and maintenance needs.

### 4.7 构建复杂 Agent 的挑战
**中文问题：** 构建复杂 Agent 时最主要的挑战是什么？

**English Question:** What are the main challenges in building a complex agent?

**中文回答：** 主要挑战包括可靠规划、工具调用错误、长任务状态管理、上下文和成本控制、不可预测行为及安全边界。需要模块化设计、可观测日志、失败重试与终止机制、权限限制，以及覆盖正常和异常情况的端到端评测。

**Simple English Answer:** Main challenges include reliable planning, tool errors, long-term state, context and cost limits, unpredictable behavior, and safety. Use modular design, useful logs, clear retry and stop rules, limited permissions, and end-to-end tests for both normal and failure cases.

### 4.8 多智能体系统
**中文问题：** 什么是多 Agent 系统？相较于单 Agent 有何优势和复杂性？

**English Question:** What is a multi-agent system? What benefits and extra challenges does it bring?

**中文回答：** 多 Agent 系统由多个角色或策略不同的 Agent 协作完成任务。它可并行分工、交叉检查并处理复杂子任务，但会增加通信、协调、延迟和费用，也可能重复工作或相互冲突。应明确角色、共享状态、终止条件和责任边界。

**Simple English Answer:** A multi-agent system uses several agents with different roles to work on a task. They can work in parallel, check each other, and handle subtasks. However, they add communication cost, delay, coordination problems, and possible conflicts. Define roles, shared state, stop rules, and responsibilities.

### 4.9 真实或模拟环境中的 Agent
**中文问题：** 在机器人或游戏等环境中执行任务的 Agent，与软件工具 Agent 有什么本质区别？

**English Question:** How is an agent in a robot or game environment different from an agent that uses software tools?

**中文回答：** 具身 Agent 需要从连续、可能有噪声的感知中理解环境，并在有状态、受物理约束的环境中行动。行动可能不可逆且有安全风险，还需实时控制和处理延迟。软件 Agent 通常操作离散 API，环境和结果更容易记录与回滚。

**Simple English Answer:** An embodied agent reads noisy, changing signals and acts in a stateful world with physical limits. Actions may be hard to undo and can create safety risks, so real-time control matters. A software agent usually calls discrete APIs, whose results are easier to record and reverse.

### 4.10 Agent 安全与对齐
**中文问题：** 如何确保 Agent 安全、可控并符合人类意图？

**English Question:** How can we make an agent safe, controllable, and aligned with human intent?

**中文回答：** 采用最小权限、工具白名单、输入输出校验、敏感操作人工确认、沙箱运行和审计日志。对高风险任务设置拒绝策略、预算和停止条件，并进行红队测试与持续监控。安全不能只依赖提示词或模型自我约束。

**Simple English Answer:** Use least privilege, tool allow-lists, input and output checks, human approval for sensitive actions, sandboxing, and audit logs. Add refusal rules, budgets, and stop conditions for risky tasks. Test and monitor the agent. Safety should not rely only on prompts or the model's own judgment.

### 4.11 A2A
**中文问题：** 了解 A2A 框架吗？它与普通 Agent 框架的区别是什么？

**English Question:** What is A2A, and how is it different from a regular agent framework?

**中文回答：** A2A（Agent-to-Agent）关注不同 Agent 或平台之间如何发现彼此、交换任务和传递结果。关键区别是跨 Agent 的互操作与协作协议，而不是只在一个应用内部编排工具。实际使用时还需处理身份、权限、信任和消息兼容性。

**Simple English Answer:** A2A focuses on how agents or platforms discover each other, exchange tasks, and return results. Its key idea is interoperability between agents, rather than only connecting tools inside one application. Real systems also need identity, permissions, trust, and compatible messages.

### 4.12 Agent 框架与评估指标
**中文问题：** 你用过哪些 Agent 框架？如何选型？最终场景用什么指标评价？

**English Question:** Which agent frameworks have you used? How did you choose one, and how did you measure the result?

**中文回答：** 示例模板：我试过 [框架]，根据 [模型支持、工具集成、可观测性、部署和维护成本] 选择 [方案]。我用 [任务成功率、准确率、延迟、调用次数、成本或安全指标] 评估，并通过 [基线或人工检查] 验证。只填写真实使用情况。

**Simple English Answer:** Sample: I tried [framework] and chose [solution] based on model support, tool integrations, monitoring, deployment, and maintenance cost. I measured [task success, accuracy, latency, tool calls, cost, or safety] and checked it against [a baseline or human review]. Use only your real experience.

### 4.13 Agent 微调
**中文问题：** 你微调过 Agent 能力吗？训练数据如何收集？

**English Question:** Have you fine-tuned an agent? How did you collect the training data?

**中文回答：** 示例模板：我针对 [任务] 收集了 [专家演示、工具轨迹或合成数据]，过滤错误和敏感信息，再按训练、验证和测试集划分。我使用 [训练方法]，通过成功率、工具选择正确率和安全测试评估。没有做过时应如实说明，并提出小规模验证计划。

**Simple English Answer:** Sample: For [task], I collected [expert demonstrations, tool traces, or synthetic data], removed errors and sensitive information, and split the data into train, validation, and test sets. I used [method] and measured task success, tool choice, and safety. Be honest if you have not done this.

## 5. RAG

### 5.1 RAG 与微调
**中文问题：** RAG 如何工作？相比直接微调，它主要解决什么问题？

**English Question:** How does RAG work, and what problems does it solve compared with fine-tuning?

**中文回答：** RAG 先从外部知识库检索相关内容，再把内容和问题一起交给 LLM 生成答案。它便于更新知识、提供来源，并减少模型只依赖参数记忆的风险。微调更适合改变模型行为或风格；RAG 不能保证检索内容正确，也不能自动消除幻觉。

**Simple English Answer:** RAG retrieves useful information from an external knowledge base and gives it to the LLM with the question. It is easier to update and can provide sources. Fine-tuning is more suited to changing model behavior or style. RAG still depends on good retrieval and does not remove all hallucinations.

### 5.2 RAG 流程
**中文问题：** 一个完整的 RAG 流水线有哪些关键步骤？

**English Question:** What are the main steps in a complete RAG pipeline?

**中文回答：** 常见流程是：收集和清洗数据、切块、生成嵌入并建立索引；收到问题后检索候选内容，必要时重排；把问题、上下文和约束组成提示，再生成答案；最后检查引用和质量，并记录反馈用于改进。

**Simple English Answer:** A common pipeline cleans documents, splits them into chunks, creates embeddings, and builds an index. For a question, it retrieves and may rerank relevant chunks. It then sends the question and context to the LLM, checks the answer and sources, and records feedback for improvement.

### 5.3 切块大小与重叠
**中文问题：** 如何选择切块大小和重叠长度？需要权衡什么？

**English Question:** How would you choose chunk size and overlap, and what trade-offs matter?

**中文回答：** 小块检索更精确，但可能缺少上下文、产生更多碎片；大块保留语义完整性，却可能带入噪声并增加 token 成本。可从文档结构和任务出发，设置适量重叠避免边界信息丢失，并用检索召回、答案质量和成本对不同设置做实验。

**Simple English Answer:** Small chunks can be precise but may lose context and split ideas. Large chunks preserve context but may add noise and cost more tokens. Choose sizes based on document structure and the task. Use some overlap to protect boundary information, then test retrieval quality, answer quality, and cost.

### 5.4 嵌入模型
**中文问题：** 如何选择嵌入模型？如何评估其效果？

**English Question:** How do you choose an embedding model and evaluate it?

**中文回答：** 根据语言、领域、文本长度、部署方式、延迟和费用选择模型。检索评估可看 Recall@K、Precision@K、MRR 或 nDCG；还应使用真实查询检查语义相关性，并确认模型对目标语言和领域有足够表现。

**Simple English Answer:** Choose based on language, domain, text length, deployment, latency, and cost. Retrieval metrics include Recall@K, Precision@K, MRR, and nDCG. Also test real queries and check that the model works well for your target language and subject area.

### 5.5 提升检索质量
**中文问题：** 除了向量检索，还有哪些技术可以提升 RAG 检索质量？

**English Question:** Besides vector search, what methods can improve retrieval quality in RAG?

**中文回答：** 可结合关键词与向量的混合检索、元数据过滤、查询改写、多查询扩展、重排序、父子块检索和领域词典。应先定位错误发生在召回、排序还是数据切分，再选择技术，并用标注查询集验证是否真的改善。

**Simple English Answer:** Options include hybrid keyword and vector search, metadata filters, query rewriting, multiple query variants, reranking, parent-child chunks, and domain terms. First find whether the problem is recall, ranking, or chunking. Then test the change on labeled queries.

### 5.6 Lost in the Middle
**中文问题：** 什么是 “Lost in the Middle”？如何缓解？

**English Question:** What is the “Lost in the Middle” problem, and how can we reduce it?

**中文回答：** 模型对长上下文开头和结尾的信息常利用得较好，却可能忽略中间内容。可减少无关上下文、重排证据、把最重要的信息放在显眼位置、分段处理长材料，并测试不同位置的证据是否都能被正确使用。

**Simple English Answer:** In a long prompt, a model may use information near the beginning and end better than information in the middle. Reduce irrelevant context, rank evidence, place key facts clearly, and process very long documents in parts. Test whether evidence at different positions is used correctly.

### 5.7 评估 RAG
**中文问题：** 如何全面评估 RAG 的检索和生成阶段？

**English Question:** How would you evaluate both retrieval and generation in a RAG system?

**中文回答：** 检索阶段评估相关文档是否被找到，可用 Recall@K、MRR 和 nDCG。生成阶段评估正确性、相关性、完整性、忠实度和引用准确性。还要测延迟、成本、拒答表现，并用人工评估校准自动指标。

**Simple English Answer:** For retrieval, check whether relevant documents are found using Recall@K, MRR, and nDCG. For generation, check correctness, relevance, completeness, faithfulness, and citation accuracy. Also measure latency, cost, and refusal quality, and use human review to validate automatic scores.

### 5.8 知识图谱与图数据库
**中文问题：** 什么场景适合用知识图谱或图数据库增强或替代向量检索？

**English Question:** When is a knowledge graph or graph database more useful than vector search?

**中文回答：** 当问题需要精确实体关系、多跳推理、约束查询或沿关系追踪时，图结构很有用，例如“某人任职公司的供应商是谁”。向量检索更适合语义相似内容。两者可混合使用，效果取决于图谱质量和关系维护成本。

**Simple English Answer:** Graphs are useful when questions need exact relationships, multi-step reasoning, or structured constraints, such as finding a supplier linked to a person's company. Vector search is better for semantic similarity. They can be combined, but graph quality and maintenance matter.

### 5.9 高级 RAG 范式
**中文问题：** 除了先检索后生成，还了解哪些多次或自适应检索方法？

**English Question:** What RAG methods retrieve information more than once or adapt retrieval during generation?

**中文回答：** 方法包括迭代检索、查询分解、多跳 RAG、Self-RAG 和按需检索。系统可先判断是否需要检索，再根据中间结果提出新查询或验证证据。它们能处理复杂问题，但会增加延迟和错误传播风险，需要设置停止条件和评测。

**Simple English Answer:** Methods include iterative retrieval, query decomposition, multi-hop RAG, Self-RAG, and retrieval on demand. A system can decide whether to search, create follow-up queries, and check evidence. These methods help with complex questions but add latency and can spread errors, so use clear stop rules and tests.

### 5.10 RAG 部署挑战
**中文问题：** RAG 系统实际部署会遇到哪些挑战？

**English Question:** What challenges can arise when deploying a RAG system?

**中文回答：** 挑战包括文档更新和权限同步、检索质量、数据隐私、索引成本、延迟、模型幻觉、来源追踪及系统监控。还需防止恶意文档中的提示注入，确保用户只能检索有权访问的资料，并持续评估真实查询表现。

**Simple English Answer:** Challenges include keeping documents and permissions up to date, retrieval quality, privacy, index cost, latency, hallucinations, source tracking, and monitoring. The system should resist prompt injection in documents and only retrieve data each user is allowed to see. Test it with real queries over time.

### 5.11 搜索系统与 RAG
**中文问题：** 搜索系统和 RAG 有什么区别？

**English Question:** How is a search system different from RAG?

**中文回答：** 搜索系统的主要目标是找到并展示相关文档或网页；RAG 在检索后还把内容交给生成模型，综合生成自然语言答案。RAG 可建立在搜索系统之上，但需要额外处理答案事实性、引用和生成质量。

**Simple English Answer:** A search system mainly finds and shows relevant documents or pages. RAG also gives retrieved content to a language model, which writes an answer. RAG can use a search system, but it must also check factual accuracy, sources, and answer quality.

### 5.12 开源 RAG 框架
**中文问题：** 你了解或使用过哪些开源 RAG 框架？如何选择适合的框架？

**English Question:** Which open-source RAG frameworks do you know or use, and how do you choose one?

**中文回答：** 示例回答：我了解或使用过 [如 RAGFlow、LlamaIndex、LangChain]。我根据数据连接器、解析能力、检索和重排组件、部署方式、可观测性与团队维护能力选择。应通过代表性数据做小型原型，并比较质量、延迟、成本和运维复杂度。

**Simple English Answer:** Sample: I know or have used [for example, RAGFlow, LlamaIndex, or LangChain]. I compare data connectors, parsing, retrieval and reranking, deployment, monitoring, and team experience. I build a small prototype with real data and compare quality, latency, cost, and maintenance effort.

## 6. 模型评估与 Agent 评估

### 6.1 BLEU、ROUGE 的局限
**中文问题：** 为什么 BLEU、ROUGE 等传统指标难以评估现代 LLM 的生成质量？

**English Question:** Why are BLEU and ROUGE limited for evaluating modern LLM outputs?

**中文回答：** 它们主要比较生成文本与参考文本的词面重合，无法充分判断语义正确性、事实性、推理质量、帮助程度和风格差异。同一问题可能有多种正确表达。可结合任务专用指标、事实核验、人工评估和经过校准的模型评审。

**Simple English Answer:** These metrics mainly measure word overlap with a reference. They do not fully measure meaning, factual accuracy, reasoning, usefulness, or style. A correct answer can use different words. Combine task-specific tests, fact checks, human review, and carefully checked model-based evaluation.

### 6.3 LLM-as-a-Judge
**中文问题：** 什么是 LLM-as-a-Judge？优点和潜在偏见有哪些？

**English Question:** What is LLM-as-a-Judge? What are its benefits and possible biases?

**中文回答：** 用一个 LLM 按评估标准给另一个模型的输出打分或排序。它速度快、可扩展，能处理开放式回答；但可能偏好冗长或特定表达、受提示顺序影响，也可能与被评模型共享偏差。应使用明确量表、盲测、顺序随机化，并抽样人工复核。

**Simple English Answer:** LLM-as-a-Judge uses one language model to score or compare another model's answers. It is fast and scalable for open-ended tasks. But it may prefer long answers, be affected by answer order, or share biases with the model being tested. Use clear rubrics, randomize order, and check samples with people.

### 6.4 评估事实性、推理与安全性
**中文问题：** 如何设计评估方案衡量事实性、推理能力或安全性？

**English Question:** How would you design an evaluation for factuality, reasoning, or safety?

**中文回答：** 先定义能力和失败标准，构建有代表性且防止数据泄漏的测试集。事实性可核对来源和关键主张；推理题要检查答案及中间步骤或可验证结果；安全性要覆盖正常和对抗提示，并记录拒答与不安全输出。报告分项结果和不确定性。

**Simple English Answer:** Define the skill and what counts as failure. Build a representative test set and prevent data leakage. Check factual claims against sources, verify reasoning answers, and test safety with both normal and adversarial prompts. Report separate results, refusals, unsafe outputs, and uncertainty.

### 6.5 Agent 评估难点
**中文问题：** 为什么 Agent 比基础 LLM 更难评估？评估维度有什么不同？

**English Question:** Why is an agent harder to evaluate than a base LLM, and what extra dimensions matter?

**中文回答：** Agent 会多轮决策、调用工具并改变环境状态，因此同一任务可能有多条执行轨迹。除了最终答案，还要评价任务完成率、工具使用、步骤效率、成本、鲁棒性、安全性和可恢复性。测试环境和初始状态也必须可重复。

**Simple English Answer:** An agent makes several decisions, calls tools, and changes the environment. The same task can have many action paths. Evaluate not only the final answer but also task success, tool use, efficiency, cost, robustness, safety, and recovery. Make test conditions repeatable.

### 6.6 Agent 基准测试
**中文问题：** 有哪些 Agent 评测基准？它们通常如何构建环境和任务？

**English Question:** What benchmarks evaluate agents, and how do they build tasks and environments?

**中文回答：** 常见方向包括 WebArena、SWE-bench、OSWorld、GAIA 等，分别测试网页操作、软件工程、桌面操作或综合任务。基准通常提供任务描述、受控环境、工具和成功判据。使用时要检查任务是否贴近目标场景、评测是否可复现，以及是否存在数据污染。

**Simple English Answer:** Benchmarks such as WebArena, SWE-bench, OSWorld, and GAIA test web use, software engineering, desktop control, or general tasks. They provide tasks, controlled environments, tools, and success criteria. Check that the benchmark matches your use case, is reproducible, and is not contaminated by training data.

### 6.7 Agent 过程指标
**中文问题：** 评估 Agent 时，除了最终正确性，还应关注哪些过程指标？

**English Question:** Besides final correctness, what process measures should we track for an agent?

**中文回答：** 可关注成功率、完成时间、工具调用次数、无效或重复操作、token 与 API 成本、失败恢复能力、对环境变化的鲁棒性、权限违规和人工介入次数。过程指标能帮助定位失败原因，但不能替代任务结果和安全评估。

**Simple English Answer:** Track success rate, completion time, tool calls, repeated or useless actions, token and API cost, recovery from errors, robustness, permission violations, and human interventions. These measures help explain failures, but they do not replace outcome and safety checks.

### 6.8 红队测试
**中文问题：** 什么是红队测试？它如何帮助发现 LLM 和 Agent 的安全问题与偏见？

**English Question:** What is red teaming, and how does it help find safety problems and bias in LLMs and agents?

**中文回答：** 红队测试由测试者主动设计困难或对抗性输入，尝试诱发不安全、泄露、偏见或越权行为。对 Agent 还要测试工具权限和多步攻击链。发现的问题应记录复现条件、严重程度和修复状态，并在修复后回归测试。

**Simple English Answer:** Red teaming uses difficult or adversarial inputs to find unsafe behavior, data leaks, bias, or unauthorized actions. For agents, also test tool permissions and multi-step attacks. Record how to reproduce each issue, its severity, and its fix, then test again after changes.

### 6.9 人工评估流程
**中文问题：** 如何设计人工评估准则和流程，保证结果客观且一致？

**English Question:** How can we design human evaluation rules and processes that are fair and consistent?

**中文回答：** 定义清晰、可操作的评分标准，给标注者提供示例和培训；尽可能隐藏模型身份并随机排列答案。对部分样本进行多人重复标注，计算一致性，分析分歧并修订指南。报告样本来源、评分者背景和不确定性。

**Simple English Answer:** Write clear scoring rules and train evaluators with examples. Hide model identities when possible and randomize answer order. Have multiple people rate some examples, measure agreement, discuss disagreements, and improve the guide. Report where the data came from and any uncertainty.

### 6.10 上线后的持续评估
**中文问题：** 如何持续监控已上线的 LLM 或 Agent，发现性能衰退和行为漂移？

**English Question:** How can we monitor a deployed LLM or agent for performance drops and behavior changes?

**中文回答：** 持续记录延迟、错误率、成本、用户反馈和安全事件；在保护隐私的前提下抽样审查真实输出。维护固定回归测试集，模型、提示或数据更新后重新评估，并监控输入分布变化。设置告警、回滚方案和明确的责任流程。

**Simple English Answer:** Track latency, errors, cost, user feedback, and safety incidents. Review sampled outputs while protecting privacy. Keep a fixed regression test set and rerun it after model, prompt, or data changes. Watch for changes in user inputs, and prepare alerts, rollback plans, and clear ownership.
