# 一、大模型基础

大模型本质：Next Token Prediction（预测下一个词）

## 基本概念

### 什么是大模型

大语言模型（LLM，Large Language Model），也称大型语言模型，是一种旨在理解和生成人类语言的人工智能模型。

LLM 通常指包含数百亿（或更多）参数的语言模型，它们在海量的文本数据上进行训练，从而获得对语言深层次的理解

可以**将大语言模型想象成一个巨大的预测机器，其训练过程主要基于“猜词”**：给定一段文本的开头，它的任务就是预测下一个词是什么。模型会根据大量的训练数据（例如在互联网上爬取的文本），试图理解词语和词组在语言中的用法和含义，以及它们如何组合形成意义。它会通过不断地学习和调整参数，使得自己的预测越来越准确；

一个大模型从无到有，大致要经过四个阶段。先是预训练，用海量文本让模型学会语言和知识；再是后训练，通过监督微调、强化学习、蒸馏等手段，让模型学会遵循指令、使用工具、完成特定任务；然后是评测，确认模型在目标任务上的表现达标；最后是部署上线，以 API 或私有化服务的形式被应用调用，并在运行中持续监控、迭代。

### 涌现能力

区分大语言模型（LLM）与以前的预训练语言模型（PLM）最显著的特征之一是它们的 涌现能力

**[涌现能力](https://arxiv.org/pdf/2206.07682)**，什么是涌现能力？在较小的模型中不出现，而在较大的模型中出现的能力；
主要表现在：
- 突破规模的临界点后，表现大幅度提升；
- 对某些 prompt 策略对小模型失效，而对大模型起作用

LLM 典型的涌现能力：
- 上下文学习：上下文学习能力是由 GPT-3 首次引入的。这种能力允许语言模型在提供自然语言指令或多个任务示例的情况下，通过理解上下文并生成相应输出的方式来执行任务，而无需额外的训练或参数更新。
- 指令遵循：通过使用自然语言描述的多任务数据进行微调，也就是所谓的 指令微调。LLM 被证明在使用指令形式化描述的未见过的任务上表现良好。这意味着 LLM 能够根据任务指令执行任务，而无需事先见过具体示例，展示了其强大的泛化能力。
- 逐步推理：小型语言模型通常难以解决涉及多个推理步骤的复杂任务，例如数学问题。然而，LLM 通过采用 思维链（CoT, Chain of Thought） 推理策略，利用包含中间推理步骤的提示机制来解决这些任务，从而得出最终答案。据推测，这种能力可能是通过对代码的训练获得的

### 常见大模型

**国际知名**
- Meta: Llama系列
- OpenAI: GPT系列
- Google: Gemini
- Anthropic: Claude系列

**国产主流**
- 深度求索: DeepSeek
- 阿里: QWen系列
- 百度: 文心大模型
- 智谱清言: GLM系列

## [Token](./LLM原理.md#token)

## 上下文窗口

- [上下文窗口限制](https://javaguide.cn/ai/llm-basis/llm-operation-mechanism.html)

上下文窗口（或称“上下文长度”）是 LLM 的“工作记忆”（Working Memory）。它决定了模型在任何时刻可以处理或“记住”的文本量（以 Token 为单位）。
- 对话连续性：它决定了模型能进行多长的多轮对话而不遗忘早期细节。
- 单次处理能力：它决定了模型一次性能够处理的最大文档、代码库或数据样本的大小。

“模型支持 128K/200K/1M”指的是 一次调用里能放进模型的总 Token 上限。大多数模型的上下文窗口包含输入与输出的总和，但部分供应商（如 Google Gemini）对输入和输出分别设限，请查阅具体 API 文档

- System Prompt：调节模型行为的系统指令（通常对用户隐藏，但占用窗口）。
- User Prompt：业务数据与指令。
- 多轮对话历史：过往的消息记录。
- RAG 检索片段：从外部知识库检索到的补充信息。
- 工具调用 Schema：函数定义与参数结构。
- 格式开销：特殊字符、换行符、Markdown 标记等。
- 模型生成的输出 Token：（关键） 输出也占用上下文窗口

输出限制：上下文窗口（Context Window）≠ 最大生成长度。许多模型支持 128K 甚至 1M 输入，但单次输出上限因 API 而异：OpenAI Chat Completions API 使用 max_tokens 参数（GPT-4o 最大 16K 输出），部分新模型支持 max_completion_tokens（如 o1 系列），DeepSeek V3 最大输出 8K

## [LLM 参数](../LLM应用/Prompts.md#4大模型设置)

- [Temperature & Top-p：掌控大模型的创造力开关](https://www.bilibili.com/video/BV1taSFBNEG4/)

### 常见参数

大语言模型预测下一个token时会先输出所有token的概率值，有不同的方法来控制选择哪一个token作为输出，主要以下4个参数
1. `温度（Temperature）`: 控制 temperature 参数来控制 LLM 生成结果的随机性与创造性，较高的温度将导致较低的概率，即更多的创造性输出。较低的温度将导致更高的概率，即更可预测的输出。因此，温度是微调模型性能的关键；简单来说，temperature 的参数值越小，模型就会返回越确定的一个结果；
2. `Top-K`: 模型输出是在概率在 top-k 的范围里随机选择一个，K值越大，选择范围越广，生成的文本越多样；K值越小，选择范围越窄，生成的文本越趋向于高概率的词。 k=1就是直接选择最高概率的token输出
3. `Top-p`: 通过累积概率来限定范围，截断长尾词，top-p=0.5 表示随机采样的范围是概率在前50%的tokens， top-p 选择的tokens数是动态的
    - Top-k 固定保留 k 个，不管概率分布长什么样；
    - Top-p 根据概率自适应调整候选数量。实践中 Top-p 更常用，因为它能自动适应不同的概率分布。
4. `max-tokens`: 到上限会被强制截断——模型正写到一半也会被“掐断”。常见后果：JSON 缺右括号、列表缺最后几项、句子写了一半；Stop Sequences（停止词）是软切断，可以指定一些字符串（如 "\n\n" 或 "```"），模型生成到这些内容时会自动停止。但如果 stop 设计不当，可能提前截断关键字段；对于支持思维链的模型（如 DeepSeek-R1），max_tokens 的值通常包含思考过程 + 最终回答两部分
5. Repetition / Presence / Frequency Penalty：防止“复读机”：Penalty 参数就是用来缓解这类问题的，它们在解码时降低已出现 Token 的分数

    | 参数 | 作用 | 通俗理解 |
    | --- | --- | --- |
    | Repetition Penalty | 降低所有已出现 Token 的概率 | “说过的词，再说就扣分” |
    | Presence Penalty | 只要 Token 出现过就扣分（不看次数） | “鼓励聊新话题” |
    | Frequency Penalty | Token 出现次数越多扣分越重 | “同一个词说了三遍？重罚” |

    1.  **Repetition Penalty**：是一个“通用型”的重复惩罚，会对所有出现过的词都降低概率，是最常用的防重复手段。
    2.  **Presence Penalty**：更偏向“话题多样性”，只要某个词出现过，就一直扣分，所以会逼着模型用新词、说新内容，适合写创意文本或发散对话。
    3.  **Frequency Penalty**：更偏向“次数惩罚”，同一个词用得越多，惩罚越重，专门用来对付“一句话反复说、车轱辘话”的问题。

    注意：
    - 结构化输出别乱加 Penalty：JSON 里字段名（如 "name"、"score"）需要反复出现，加了 Repetition Penalty 可能把必须出现的字段名也“惩罚掉”，导致输出残缺。
    - RAG 问答别加 Presence Penalty：它会鼓励模型“说点新东西”，反而降低对检索内容的忠实度（faithfulness），增加幻觉风险
6. Logprobs（对数概率）：可以理解为模型对该 Token 的“确信程度”：logprob 越接近 0，模型越确信；值越小（如 -5.0），说明模型越“犹豫”

```py
import torch
import torch.nn.functional as F
import numpy as np
# numpy 与 torch 如果版本冲突，需要将 numpy 降级为：1.26.4
inputs = np.array([[2.0, 1.0, 0.1]])
def calculate(temperature):
    logits = torch.tensor(inputs / temperature)
    softmax_scores = F.softmax(logits, dim=1)
    print(f"temperature = {temperature} {softmax_scores.cpu().numpy()}")
if __name__ == "__main__":
    calculate(1.0)
    calculate(0.1)
    calculate(10)
```

### Temperature

工作原理很简单：在 softmax 之前，先把所有分数除以温度值 T。

$p(t) = softmax(z_t / T)$

- (T ≈ 1)：保持原始分布。
- (T < 1)：分布更尖锐，更倾向选择高概率 Token（更“稳”、更少发散）。
- (T > 1)：分布更平坦，低概率 Token 更容易被采样到（更“灵感”、也更容易偏离约束）。

温度越低，输出越确定、越“稳”；温度越高，输出越随机、越“野”。

- 低温度（0.1~0.4）:接近0的值会使模型更加确定和集中。它会持续选择概率最高的标记 (token)。这会使输出更可预测、更连贯，并严格遵循训练数据中最可能出现的模式。在需要事实准确性、一致性或可预测性的任务中，使用低温度，比如：
        - 事实问答
        - 代码生成，比如：结构化提取 / JSON 输出
        - 事实文本总结
        - 分类
- 高温度（>0.8）：接近1（甚至略高于1）的值会增加随机性。模型更有可能选择概率较低的标记，从而产生更多样化、更有创意、有时甚至出乎意料的输出。然而，极高的温度也可能导致文本连贯性差或毫无意义。在需要创意、尝试或多变性的任务中，使用高温度：
    - 头脑风暴想法
    - 创意写作（故事、诗歌）
    - 生成多个不同选项
    - 更具对话性或多样化的聊天机器人回复

### 思维链模式的参数限制

部分模型（如 DeepSeek-R1、OpenAI o1）支持“思维链模式”（Thinking Mode），在生成最终回答前会先输出一段内部推理过程。这类模型有特殊的参数约束：

不支持的采样参数：思维链模式下，以下参数通常被忽略：
- temperature、top_p：采样控制参数
- presence_penalty、frequency_penalty：惩罚参数

原因：思维链模式的设计目标是让模型“自由思考”，采用模型内部固定的采样策略（具体实现因供应商而异），用户传入的采样参数会被忽略。

### 常见组合

| 组合 | 效果 | 适用场景 |
| --- | --- | --- |
| T=0（贪婪解码） | 永远选最高分，完全确定 | 结构化输出、可复现场景 |
| 低温 + Top-p=0.9 | 相对稳定，但允许措辞上有些变化 | 分析报告、摘要 |
| 中高温 + Top-p=0.95 | 多样性较高，但排除了极端离谱选项 | 创意写作、对话 |

参数组合使用场景：

| 场景 | Temperature | Top-p | Penalty | 其他建议 |
| --- | --- | --- | --- | --- |
| JSON / 结构化输出 | 0 ~ 0.3 | 1.0 | 保持默认 | 配合 Strict Mode + 重试策略 |
| 代码评审 / 技术分析 | 0.4 ~ 0.7 | 0.9 | 保持默认 | 结合 CoT Prompt |
| 多轮对话 | 0.6 ~ 0.8 | 0.9 | 适度开启 | 控制历史消息长度 |
| 创意写作 / 头脑风暴 | 0.8 ~ 1.2 | 0.95 | 按需开启 | 接受输出多样性，做好后处理 |
| 思维链模型 | —（不支持） | — | — | 通过 Prompt 控制，非采样参数 |

### 防止重复

LLM 有时会陷入"复读机"模式——反复输出相同内容。两个常用参数来缓解：
- Repetition Penalty（1.0-1.3）：降低已出现 Token 的概率。值越高惩罚越强，但太高会导致输出不通顺。
- Frequency Penalty（0.0-0.3）：按频率惩罚——出现次数越多的 Token 被惩罚越重。

## 大模型调用

### CPU 与 GPU

- [The difference between CPU and GPU](https://www.intel.com/content/www/us/en/products/docs/processors/cpu-vs-gpu.html)

**CPU（Central Processing Unit），即中央处理器**；是电脑、手机等众多电子产品的“心脏”。它主要负责执行程序指令、进行算术和逻辑运算以及控制和协调计算机各个部件。为了满足处理各种不同数据的强大通用性能，CPU 的内部结构设计非常复杂。CPU 由多个核心组成，每个核心又包含算术逻辑单元、控制单元和高速缓存等组件，并且可以独立地执行任务。至今为止，所有的 CPU 都遵循冯·诺依曼体系结构的基本工作流程：取指令，指令译码，执行指令，数据回写，然后再取下一个指令、译码、执行、回写，重复进行直到程序结束。通过这种工作流程，CPU 能够有效地执行程序，并控制整个系统的运行；

**GPU（Graphics Processing Unit），即图形处理器**，顾名思义，一种专门用来处理图形和图像计算的处理器。GPU 最初是为图形渲染和显示而设计的，用于加速计算机中图像的处理，例如在视频游戏、电影渲染、图形设计等方面。它只有少量的控制单元和缓存单元，绝大部分的空间用来堆放运算单元，主要负责完成许多计算密集型任务

CPU 和 GPU 之间存在显著差异，是因为它们各自针对不同的目标和需求来设计，具体体现在：
- CPU 需要有强大的通用性，以处理各种不同类型的数据，同时需要进行逻辑判断，包括大量的分支跳转和中断处理，这导致内部结构异常复杂。
- GPU 主要面向类型高度统一、相互无依赖的大规模数据，并在纯净的计算环境中执行，因此不需要处理复杂的逻辑操作。

这就导致了 CPU 和 GPU 呈现出非常不同的架构：

![](../image/CPU-vs-GPU.png)

CPU 拥有较大的缓存单元以及复杂的逻辑控制单元，相比之下计算能力只是 CPU 很小的一部分。而 GPU 则拥有数量众多的计算单元和超长的流水线，但只有非常简单的逻辑控制以及较小的缓存单元。

**设计理念**：CPU 和 GPU 的设计理念也截然不同。
- 首先，**CPU 是基于低延迟（Low Latency）设计的**：
    - 强大的运算单元：CPU 拥有数量较少但是单个计算性能更强的运算单元，可以减少操作延时，更快地响应。
    - 大容量缓存：将一部分数据存储到高速缓存当中，使得高延迟的内存访问转换为低延迟的缓存访问。
    - 复杂的控制单元：分支预测（Branch Prediction）机制可以降低分支延时；数据转发（Data Forwarding）机制降低数据延时。
- **GPU 则是基于高通量（High Throughput）设计的**：
    - 精简的运算单元：GPU 拥有大量的运算单元，虽然单个单元的性能比不上 CPU，但可以支持非常多的线程（Thread）从而达到非常大的吞吐量。
    - 小容量缓存：与 CPU 不同，GPU 缓存的目的并不是用来存储后面需要访问的数据，而是为线程提供服务，如果有很多线程需要访问同一个相同的数据，缓存会合并这些访问，然后再去访问内存。
    - 简单的控制单元：GPU 的控制单元没有分支预测和数据转发机制。

> CPU 更擅长一次处理一项任务，而 GPU 则可以同时处理多项任务。

### 大模型文件

![](../image/大模型文件.png)

### 通过 GPU 调用LLM

如何查看 GPU：`nvidia-smi`，看机器上的nvidia显卡
- 驱动
- cuda
- 显卡型号
- 显存
- 利用率

<details>
    <summary>命令：nvidia-smi 输出</summary>

```
Fri Oct  4 16:04:01 2024       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 450.57       Driver Version: 450.57       CUDA Version: 11.0     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  TITAN RTX           Off  | 00000000:04:00.0 Off |                  N/A |
| 40%   28C    P8     1W / 280W |  13896MiB / 24220MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
|   1  TITAN RTX           Off  | 00000000:08:00.0 Off |                  N/A |
| 41%   26C    P8    15W / 280W |  11586MiB / 24220MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
|   2  TITAN RTX           Off  | 00000000:0C:00.0 Off |                  N/A |
| 41%   25C    P8    12W / 280W |  23315MiB / 24220MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
|   3  TITAN RTX           Off  | 00000000:0F:00.0 Off |                  N/A |
| 41%   26C    P8    14W / 280W |  14865MiB / 24220MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
|    0   N/A  N/A      4784      C   ...a_v11/ollama_llama_server    11161MiB |
|    0   N/A  N/A      6508      C   ...onda3/envs/llm/bin/python     2025MiB |
|    0   N/A  N/A     36275      C   ...on-webui/venv/bin/python3      707MiB |
|    1   N/A  N/A      4784      C   ...a_v11/ollama_llama_server    11583MiB |
|    2   N/A  N/A      4784      C   ...a_v11/ollama_llama_server    11161MiB |
|    2   N/A  N/A     50936      C   ...onda3/envs/llm/bin/python    12151MiB |
|    3   N/A  N/A      4784      C   ...a_v11/ollama_llama_server    11647MiB |
|    3   N/A  N/A     36275      C   ...on-webui/venv/bin/python3     3215MiB |
+-----------------------------------------------------------------------------+
```

</details>

（1）设置使用的 GPU，不指定默认全部
```py
os.environ["CUDA_VISIBLE_DEVICES"] = '0'
```
（2）加载分词器 tokenizer
```py
tokenizer = AutoTokenizer.from_pretrained(model_path, trust_remote_code=True)
```
（3）加载模型
```py
model = AutoModel.from_pretrained(model_path, device_map='auto', trust_remote_code=True)
```
（4）推理
```py
model.chat(
    tokenizer=tokenizer,
    prompt='你好',
    history=[],
    temperature=0.1,
    top_p=0.8,
    top_k=20
)
```

### 本地部署 CPU 调用 LLM

![](../image/大模型部署方式区别.png)

可以使用 ollama 工具
- 安装大模型
- openai 接口
```py
from openai import OpenAI
client =  OpenAI(
    base_url='http://localhost:11434/v1',
    api_key='qwen2:1.5b'
)
chat_completion = client.chat.completions.create(
    messages=[
        {'role': 'user', 'content': '你好'}
    ],
    model='qwen2:1.5b'
)
print(chat_completion.choices[0].message.content)
```

### API 调用大模型

```py
from openai import OpenAI
client =  OpenAI(
    base_url='https://api.deepseek.com/v1',
    api_key='<deepseek api key>'
)
chat_completion = client.chat.completions.create(
    messages=[
        {'role': 'system', 'content': '你是一个有用的小助手'},
        {'role': 'user', 'content': '你好'}
    ],
    model='qwen2:1.5b'
)
print(chat_completion.choices[0].message.content)
```

## 大模型推理

- [推理框架 DeepInfer-DeepSeek 开源](https://github.com/deepseek-ai/DeepInfer)
- [一款用于Apple M系列芯片的 AI 模型的高性能推理引擎](https://github.com/trymirai/uzu)
- [LLM推理优化技术](https://mp.weixin.qq.com/s/KRUfF4r1_e3I32FzSSlypg)
- [一文梳理主流大模型推理部署框架：vLLM、SGLang、TensorRT-LLM、ollama、XInference](https://mp.weixin.qq.com/s/Fsaz7PAUSiKizl_lw-KSeg)
- [LLM 推理/微调优化的灵活框架](https://github.com/kvcache-ai/ktransformers)
- [LMCache 是一个 LLM 服务引擎扩展，用于减少 TTFT 并提高吞吐量](https://github.com/LMCache/LMCache)
- [AirLLM 大幅降低了推理内存占用，让 70B 大语言模型能在单张 4GB 显卡上运行](https://github.com/lyogavin/airllm)

### 概述

所谓推理，指的是对模型的推理。就是用训练好的模型，根据输入、计算输出的过程。

推理框架，则是负责把这件事做好：把模型加载到各类硬件和软件环境上，接收请求、组织计算，并返回结果。

### llama.cpp

[llama.cpp](https://github.com/ggml-org/llama.cpp) 是一个模型推理框架，采用纯 C/C++ 实现，无需依赖 PyTorch、TensorFlow 等重型框架，通过静态编译生成单一可执行文件，在资源受限环境中展现出独特优势。

**量化技术**：在深度神经网络模型的开发流程中，结构设计完成后，训练阶段的核心任务是通过大量数据调整模型的**权重参数**。这些权重通常以浮点数的形式存储，常见的精度包括 16 位（FP16）、32 位（FP32）和 64 位（FP64）。训练过程通常依赖 GPU 的强大算力来加速计算，但这也带来了较高的硬件需求。为了降低这些需求，量化技术应运而生。

**量化的原理**：概括来说就是通过降低权重参数的精度，减少模型对计算资源和存储空间的要求，从而使其能够在更多设备上运行

llama.cpp 的量化实现依赖于作者 Georgi Gerganov 开发的另一个库——ggml。ggml 是一个用 C/C++ 实现的机器学习库，专注于高效处理神经网络中的核心数据结构——**张量（tensor）**。

张量是多维数组的泛化形式，广泛用于 TensorFlow、PyTorch 等主流深度学习框架中。通过改用 C/C++ 实现，ggml 不仅支持更广泛的硬件平台，还显著提升了计算效率。这种高效的设计为 llama.cpp 的诞生提供了坚实的基础，使其能够在资源受限的环境中实现高性能的模型推理。

量化技术的核心在于权衡精度与效率。通过降低权重参数的精度，模型的计算量和存储需求大幅减少，但同时也可能引入一定的精度损失。因此，量化算法的设计需要在压缩率和模型性能之间找到最佳平衡点。

### vllm

- [vLLM Metal is a plugin that enables vLLM to run on Apple Silicon Macs](https://github.com/vllm-project/vllm-metal)
- [深入理解 vLLM](https://www.aleksagordic.com/blog/vllm)
- [vLLM：基于PyTorch的高性能推理引擎](https://github.com/vllm-project/vllm)
- [vLLM 推理过程](https://mp.weixin.qq.com/s/us6p-06Fx2-5JZIpz-dtpQ)

`vLLM` 框架是一个高效的大语言模型**推理和部署服务系统**，具备以下特性：
- **高效的内存管理**：通过 `PagedAttention` 算法，`vLLM` 实现了对 `KV` 缓存的高效管理，减少了内存浪费，优化了模型的运行效率。
- **高吞吐量**：`vLLM` 支持异步处理和连续批处理请求，显著提高了模型推理的吞吐量，加速了文本生成和处理速度。
- **易用性**：`vLLM` 与 `HuggingFace` 模型无缝集成，支持多种流行的大型语言模型，简化了模型部署和推理的过程。兼容 `OpenAI` 的 `API` 服务器。
- **分布式推理**：框架支持在多 `GPU` 环境中进行分布式推理，通过模型并行策略和高效的数据通信，提升了处理大型模型的能力。
- **开源共享**：`vLLM` 由于其开源的属性，拥有活跃的社区支持，这也便于开发者贡献和改进，共同推动技术发展。

## LLM 部署

- [LLMFit:一个命令就能查找硬件上运行的设备](https://github.com/AlexsJones/llmfit)
- [GPT4All：在任何设备上运行本地 LLM](https://github.com/nomic-ai/gpt4all)
- [Xinference-模型服务变得简单](https://github.com/xorbitsai/inference)
- [huggingface-开源大模型](https://huggingface.co/)
- [Shimmy: The 5MB Alternative to Ollama](https://github.com/Michael-A-Kuykendall/shimmy)
- [ModelScope是阿里巴巴推出的开源模型即服务（MaaS）平台](https://www.modelscope.cn/home)
- [huggingface: 机器学习（ML）和数据科学平台及社区](https://huggingface.co/)
- [EXO-分布式 AI 集群](https://github.com/exo-explore/exo)
- [计算 LLM 推理所需的 GPU 内存](https://selfhostllm.org/)
- [如何拥有一个无限制、可联网、带本地知识库的私人 DeepSeek](https://mp.weixin.qq.com/s/qeKrwJXz_QJE6eNwUOhjsA)
- [Run AI models, locally and privately](https://lmstudio.ai/)

### 显卡需求和推荐模型

使用 int4 + QLora 训练（效果并不会比Full-finetuning差多少，lora rank设置较大且应用到所有层）8K 上下文时，显存16GB的显卡则可以训练 20B 以下模型，显存24GB的显卡则可以训练 32B（含）以下模型。

推荐微调 1-7B 模型。推荐性价比显卡：4090，计算能力和显存带宽都足够好，比L40等商业卡还好用。

### 服务商

- [AutoDL部署 Deepseek](https://zhuanlan.zhihu.com/p/23213698282)
- [google：免费提供 T4 等显卡，显存16GB](https://colab.research.google.com/)
- [新用户赠送 100h GPU 时间（16G、24G显卡）](https://modelscope.cn/)
- [每日签到可以领取免费 GPU 时间，但是限制框架只能使用 Paddle](https://aistudio.baidu.com/)
- [注册送 50元，4090显卡 2元/小时](https://console.ebcloud.com/)
- [显卡型号众多（适合测试模型在不同显卡上的性能），4090 2-3元/小时](https://www.autodl.com/)
- https://www.suanlix.cn/
- https://www.runpod.io/

### ollama

- [Ollama-运行大模型框架](https://github.com/ollama/ollama)
- [ollama-基本使用](https://github.com/datawhalechina/handy-ollama)

### MLX

- [omlx: MacOS 原生 MLX 服务器，支持智能缓存](https://github.com/jundot/omlx)
- [MLX LM 是一个 Python 包，用于使用 MLX 在 Apple 芯片上生成文本和微调大型语言模型](https://github.com/ml-explore/mlx-lm)
- [MLX 模型列表](https://huggingface.co/mlx-community)

安装：
```bash
conda create -n mlx python=3.11 -y
conda activate mlx
pip install mlx mlx-lm
```
聊天：首次运行会自动从 HuggingFace 下载模型
```bash
mlx_lm.chat --model mlx-community/Llama-3-8B-Instruct-4bit
```
Python 调用：
```py
from mlx_lm import load, generate
model, tokenizer = load(
    "mlx-community/Qwen2.5-7B-Instruct-4bit"
)
prompt = "解释一下 Transformer 的注意力机制"
response = generate(model, tokenizer, prompt)
print(response)
```
启动 API 服务（类似 Ollama）：
```bash
mlx_lm.server \
  --model mlx-community/Qwen2.5-7B-Instruct-4bit \
  --port 8080
```

## 大模型调优

- [垂域大模型 SFT/RAG 调优效率翻倍](https://mp.weixin.qq.com/s/EBpHyP5O7LWHVe9mf6DB7w)

## 大模型评测

- [Benchmark Leaderboard Race](https://huggingface.co/spaces/davanstrien/benchmark-race)
- [开源大模型 Benchmark](https://mp.weixin.qq.com/s/TNWcjmognQ01zEVcNo-KDA)
- [One-Eval 是一个面向大模型的自动化评测框架，核心目标是实现 NL2Eval：一句话从用户需求到优雅的模型评测报告](https://github.com/OpenDCAI/One-Eval)-[One-Eval 配置指南](https://wcny4qa9krto.feishu.cn/wiki/AJX6w5SbGiJxctkQQdfckVqKnYf)
- [LLM Leaderboards-大模型评估排行榜](https://scale.com/leaderboard)
- [LLM 评估标准](https://mp.weixin.qq.com/s/kQIcb6gggF5wf08qjuJcyQ)
- [LMArena 是由 LMSYS 组织的大众盲测竞技场。用户输入问题，两个匿名模型回答，用户凭感觉选哪个好](https://lmarena.ai/leaderboard)
- [GPQA Diamond (Graduate-Level Google-Proof Q&A) 是一套由领域专家编写的、Google 搜不到答案的博士级难题](https://www.vals.ai/benchmarks/gpqa)

### 如何分辨大模型的优劣

模型大小对模型能力的影响：涌现能力

### 大模型评测

- [评估大模型的指标、框架和数据集](https://github.com/openai/evals)
- [MMLU-Massive Multitask Language Understanding](https://arxiv.org/abs/2406.01574)
- [FlagEval-大模型评测平台](https://flageval.baai.ac.cn/#/home)
- [Opencompass-OpenCompass是由上海人工智能实验室开发的开源大模型评测平台，支持100+评测数据集和多种主流模型](https://opencompass.org.cn/home)

主要评测步骤：
- 维度：评测哪些能力；
- 数据：在什么数据上评测；
- 指标：如何判断评测结果好坏；

### 大模型评测指标

#### 主流学术 Benchmark

- **MMLU / MMLU-Pro** 是最广泛引用的综合能力测试。MMLU 涵盖 57 个学科领域，从高中数学、历史、法律到医学和计算机科学，全部是四选一的单项选择题。MMLU-Pro 难度更高、选项更多，也更强调推理。可以把它理解成一套超全面的「文化水平考试」，考的是模型的知识广度和推理基础；
- **HumanEval、MBPP 和 SWE-bench Verified** 是代码能力的基准测试。HumanEval 由 OpenAI 设计，包含 164 道编程题，每道题给出函数签名和 docstring，要求生成完整的函数实现，然后用隐藏的测试用例验证正确性。SWE-bench Verified 更接近真实软件工程，让模型修真实 GitHub issue，能更好评估代码理解、修改和测试能力。Pass@k 是常见指标，表示生成 k 个候选代码，至少 1 个能通过所有测试的比例；
- GSM8K、MATH、GPQA 测试数学和科学推理能力。GSM8K 是小学数学应用题，考基础的四则运算和逻辑推理；MATH 是竞赛数学，包含代数、几何、组合数学等；GPQA 更偏研究生级别的科学问答，很多题需要物理、化学、生物等专业知识和多步推理；
- MT-Bench、Arena、τ-bench 更偏对话和 Agent / Tool Use 能力。MT-Bench 设计了一系列需要多轮交互的场景，用「LLM-as-Judge」方式给回答打分；Chatbot Arena 更像用户真实偏好投票；τ-bench 这类评测会看模型在工具调用、多轮状态管理、业务流程里的表现，更贴近 Agent 应用；
- HELM、LiveBench、Humanity’s Last Exam 是更综合或更新型的评测。HELM 覆盖准确率、鲁棒性、公平性、有害性等多个维度；LiveBench 会持续更新题目，降低数据污染；Humanity’s Last Exam 则主打更难、更广的综合知识和推理。它们比单一指标更全面，但也更复杂。然而，这些看起来很权威的指标，有一个很难回避的系统性缺陷；

> Benchmark 的局限性：数据污染问题

## 专业LLM

### 金融 LLM

- [Kronos 是首个面向金融市场的解读 K 线图基础模型](https://github.com/shiyu-coder/Kronos)

### 其他

- [医学大型语言模型实用指南](https://github.com/AI-in-Health/MedLLMsPracticalGuide)

## LLM安全

- [专注于大型语言模型 （LLM） 的安全相关论文、文章和资源的精选列表](https://github.com/ydyjya/Awesome-LLM-Safety)
- [promptfoo 是一款适合开发者的本地工具，用于测试大型语言模型应用](https://github.com/promptfoo/promptfoo)
    测试你的提示词、代理和 RAGs。AI 红团队、渗透测试和 LLM 漏洞扫描。比较 GPT、Claude、Gemini、Llama 等软件的性能。简单的声明式配置，集成命令行和 CI/CD 集成

## 中文大模型

- [开源的中文大语言模型](https://github.com/HqWu-HITCS/Awesome-Chinese-LLM)
- [中文LLaMA模型和指令精调的Alpaca大模型](https://github.com/ymcui/Chinese-LLaMA-Alpaca)

# 二、模型微调

- [论文：从基础到突破微调LLM的终极指南](https://arxiv.org/pdf/2408.13296v1)
- [The Comprehensive Guide to Fine-tuning LLM](https://medium.com/data-science-collective/comprehensive-guide-to-fine-tuning-llm-4a8fd4d0e0af)
- [LLM 推理/微调优化的灵活框架](https://github.com/kvcache-ai/ktransformers)
- [用于预训练和微调 AI 模型的深度学习框架](https://github.com/Lightning-AI/pytorch-lightning)
- [Claude to Fine-Tune an Open Source LLM](https://huggingface.co/blog/hf-skills-training)

## 模型微调基础

### 模型微调的概念

微调是采用预训练模型并在特定领域数据集上进一步训练它的过程。Transformer 允许访问适合各种任务的大量预训练模型。微调这些模型是提高模型以更高的准确性执行特定任务（例如情感分析、问答或文档摘要）的能力的关键步骤

### 长文本、RAG、微调

| 对比维度 | 长文本处理 | 知识库 | 微调 |
|---------|-----------|--------|------|
| **核心目标** | 理解和生成长篇内容 | 提供背景知识，增强回答能力 | 优化模型在特定任务或领域的表现 |
| **优点** | 连贯性强，适合复杂任务 | 灵活性高，可随时更新 | 性能提升，定制化强 |
| **缺点** | 资源消耗大，上下文限制 | 依赖检索，实时性要求高 | 需要标注数据，硬件要求高 |
| **适用场景** | 写作助手、阅读理解 | 智能客服、问答系统 | 专业领域、特定任务、风格定制 |
| **额外数据** | 不需要，但可能需要优化上下文长度 | 需要知识库数据 | 需要特定领域的标注数据 |
| **重新训练** | 不需要，但可能需要优化模型 | 不需要，只需更新知识库 | 需要对模型进行进一步训练 |
| **技术实现** | 扩大上下文窗口 | 检索+生成（RAG） | 调整模型参数 |
| **数据依赖** | 无需额外数据 | 依赖结构化知识库 | 需要大量标注数据 |
| **实时性** | 静态（依赖输入内容） | 动态（知识库可随时更新） | 静态（训练后固定） |
| **资源消耗** | 高（长文本计算成本高） | 中（需维护检索系统） | 高（训练算力需求大） |
| **灵活性** | 中（适合单次长内容分析） | 高（可扩展多知识库） | 低（需重新训练适应变化） |

为什么要做模型微调？通用大模型在特定领域或任务表现可能不佳，微调可实现领域专业化、适配不同任务、纠偏能力，还能保障数据安全，且成本效率高于从头训练，故需模型微调。相比长文本、知识库，微调能深度内化专业知识与任务逻辑，无需依赖实时检索或长文本处理，定制化强，显著提升特定场景性能，且数据安全可控，成本效率更高；

微调相当于让模型去上了一门课，知识已经「内化」到脑子里了。考试的时候是闭卷考试，模型靠「记忆」来回答。但记忆可能会出错，而且新知识需要重新上课（重新训练）。

RAG 则相当于给模型配了一个参考书架，考试的时候是开卷考试，模型可以翻书找答案。参考书可以随时更新，新增知识不需要重新训练模型

适应场景：
- 大多数场景下，优先选 RAG：尤其是需要回答的内容必须严格基于特定文档（比如法律条款、产品手册、公司制度），或者知识更新频繁（比如新闻问答、股票分析），或者涉及大量私有数据没法全部用来微调，再或者需要回答可追溯、有出处的场景，RAG 都是最合适的选择；
- 微调：一是你需要模型输出特定的风格或格式，比如客服话术、法律文书格式，这种「风格」层面的需求微调更擅长。二是你需要模型学会某种「能力」而不仅仅是「知识」，比如学会用某种特定的编程语法，这种需要内化的能力微调效果更好。三是你的数据量不大且不经常更新，而且对推理速度有很高要求，不想每次查询都走检索流程

### 模型微调适合场景

微调更适合处理另外一类问题：
- 模型明明知道规则，但输出格式总是不稳；
- 模型能回答，但话术不符合业务口径；
- 模型会做任务，但步骤顺序经常乱；
- 多个答案都没错，但业务更偏好其中一种；
- 小模型能力不够，想学习大模型在固定任务上的回答范式

> RAG 解决外部知识进入上下文的问题，微调解决模型行为模式被参数吸收的问题

### 微调方式

#### SFT：给模型看高质量示范

SFT: Supervised Fine-Tuning，监督微调，SFT 就是给模型看“输入应该怎么对应输出”的高质量示范，让模型模仿这种回答方式。

比如客服退款场景。用户说：“我这个订单能退吗？”
- 一个差的回答是：“能退。”
- 一个更好的示范是：“请先提供订单号，我会查询订单状态、支付时间和商品类型，再根据平台退款规则判断是否满足退款条件。”

SFT 数据就是大量这种“问题 + 标准回答”。 SFT 的本质：学示范

**适合场景**：SFT 适合相对稳定、示范明确、可批量构造数据的任务。比如：固定 JSON 输出、工单分类、信息抽取、固定客服话术、工具调用格式、简历点评风格、小模型学习大模型输出范式；这些任务的共同点是：你能写出“好答案长什么样”。只要能稳定写出好示范，SFT 就有发挥空间。

**不适合什么**：SFT 不适合把动态知识硬塞进模型，比如商品价格等

**SFT 的风险**：SFT 最大的坑是数据质量，脏数据不是资产，是污染源，SFT 项目里，最重要的不是“我训了多少条”
- 数据从哪里来；
- 怎么清洗
- 怎么去重；
- 怎么标注质量；
- 怎么切训练集和测试集；
- 怎么做失败样本回流

#### RLHF：让模型学会“人更喜欢哪个答案”

RLHF，全称 Reinforcement Learning from Human Feedback，基于人类反馈的强化学习，RLHF 不是给模型一个标准答案，而是告诉模型：多个候选答案里，人类更喜欢哪一个；

RLHF 的典型流程：
- 先用 SFT 训练一个能按指令回答的模型
- 对同一个问题生成多个候选回答；
- 人类标注哪个回答更好；
- 用偏好数据训练 Reward Model；（Reward Model 是“评分器”，它学习人类偏好，给模型输出打分）
- 再用 PPO 这类强化学习算法优化模型；（PPO 是“优化算法”，它根据 Reward Model 的分数更新模型，同时限制模型不要偏离原模型太远）
- 用评测集和线上指标检查有没有训歪；

RLHF 用人类偏好训练奖励模型，再用强化学习算法让模型更偏向高奖励回答

**适合场景：** RLHF 适合“没有唯一标准答案，但有明显偏好”的问题

#### DPO：跳过 Reward Model 的轻量偏好优化

DPO，全称 Direct Preference Optimization，直接偏好优化，DPO 直接用“好回答 vs 差回答”的偏好对训练模型，让模型更倾向于好回答，不再单独训练 Reward Model，也不走复杂 PPO 流程

### 数据工程

- [DataPrep‑Bench：合成数据](https://github.com/haolpku/Data-Preparation-Bench)

主要流程
- 数据采集与清洗
- 数据标注与增强
- 数据集划分

### 微调的核心流程

- 选择预训练模型
- 数据准备与清洗：选择高质量的数据集
- 微调技术要点：设置超参数、选择合适的训练方法
- 模型评估与验证：确保微调后模型的效果

### 微调框架的选择

- pyTorch框架
  - 张量的创建、索引、运算等操作
  - 搭建神经网络，定义模型结构、前向传播、反向传播的流程
  - 案例：基于 PyTorch 的模型构建与训练之手写数字识别
- HuggingFace Transformers工具
- unsloth框架
  - unsloth 的开箱可用与高度可定制化
- LLaMA-Factory框架
- DeepSpeed

**[Unsloth](https://github.com/unslothai/unsloth) 与 LLaMA Factory对比**
- Unsloth 适合:
    - **资源受限场景**: 由于其出色的内存优化能力和快速的微调速度，非常适合在资源受限的环境中使用，如个人开发者使用消费级 GPU 进行大模型微调，或者企业在低成本硬件上进行模型实验和开发。
    - **快速迭代场景**: 对于需要快速迭代模型的场景，如学术研究中的实验验证、企业的快速原型开发等，Unsloth 的高效微调能力可以帮助用户在更短的时间内获得微调后的模型，加快项目进度。
- LLaMA Factory 适合:
    - **通用场景**: 由于其支持多种模型和训练算法，适用于各种通用的大语言模型训练和微调场景，无论是文本生成、情感分析还是机器翻译等任务，都可以使用 LLaMA Factory 进行模型的定制化训练。
    - **企业级应用**: 提供了 API Server 和一站式 WebUI Board，方便企业进行模型的管理和部署。
    - **零代码**: 适合不会写代码或代码基础比较弱的同学快速上手进行微调。

## 2、大模型训练

- [QLoRA：量化 LLM 的高效微调](https://github.com/artidoro/qlora)
- [unsloth:模型微调框架](https://github.com/unslothai/unsloth)
- [LLama-factory:整合了主流的各种高效训练微调技术](https://github.com/hiyouga/LlamaFactory) 
- [MS-Swift:魔搭社区提供的大模型与多模态大模型微调部署框架](https://github.com/modelscope/ms-swift) 
- Axolotl，YAML 配置驱动，可复现性强注重工程化和实验对比的团队
- DeepSpeed，ZeRO 分布式训练，支持万亿参数拥有大规模集群的企业和顶尖研究机构
- [Colab 是一个基于云端的编程环境](https://colab.google/)
- [LMFlow : 一个可扩展、方便和高效的工具箱，用于微调大型机器学习模型。支持所有 Decoder 模型的微调](https://github.com/OptimalScale/LMFlow)
- [FastChat 是一个开放平台，用于训练、服务和评估基于大型语言模型的聊天机器人](https://github.com/lm-sys/FastChat)
- [PEFT:参数高效微调工具库。支持 LoRA、Prefix Tuning、P-Tuning、Prompt Tuning、AdaLoRA等方法。](https://github.com/huggingface/peft)
- [LLaMA-Adapter](https://github.com/OpenGVLab/LLaMA-Adapter)
- [BELLE: 基于 LLaMA 的中文模型及微调训练工具库。](https://github.com/LianjiaTech/BELLE)
- [Linly: 基于 LLaMA 使用中文增量预训练以及微调训练的中文模型。](https://github.com/CVI-SZU/Linly)
- [Chinese-LLaMA-Alpaca: 基于 LLaMA 使用中文增量预训练以及微调训练的中文模型](https://github.com/ymcui/Chinese-LLaMA-Alpaca)

### 模型训练基本过程

大模型训练是一个三阶段流水线：预训练（Pre-training）→ 监督微调（SFT）→ 人类反馈强化学习（RLHF）。每个阶段的目标、数据、方法都不同

### 阶段一：预训练（Pre-training）——"读万卷书"

预训练是大模型训练的第一阶段，也是消耗资源最多的阶段（占整个训练成本的 99% 以上）。核心目标：让模型从海量无标注文本中学习语言的统计规律和世界知识。

训练方式非常简单粗暴：**Next Token Prediction（预测下一个词）**。给模型一段文本的前 N 个词，让它预测第 N+1 个词，预测错了就调整参数。在数万亿 Token 的语料上重复这个过程，模型就学会了语法、常识、推理、代码等能力；

训练关键数据：
- 训练数据量：10~15 万亿 Token，包括网页、书籍、代码、论文
- GPU 消耗：数万张 H100 × 数月，GPT-4 预训练估算 ~$63M，Llama 3 70B ~$30M
- 数据来源：Common Crawl、书籍、代码库、学术论文，需清洗去重、过滤低质量内容、去除有害信息
- 训练目标	Next Token Prediction（交叉熵损失），唯一目标：给定上文，预测下一个 Token 的概率分布；

预训练后的模型叫**基座模型（Base Model）**。它能力很强但"不会对话"——你问它"你好"，它可能续写"你好，欢迎来到本店"而不是回答你。因为它学到的是"续写文本"，不是"回答问题"。这就是为什么需要下一步——微调；

### 阶段二：监督微调（SFT）——"学规矩"

SFT（Supervised Fine-Tuning，监督微调）的核心目标：让基座模型从"只会续写文本"变成"能听指令、会对话"。方法是用高质量的"指令-回答"对来微调模型，让它学会按人类期望的格式和风格回答问题；

SFT 训练数据示例
```json
# SFT 训练样本格式（指令-回答对）
{
  "instruction": "请用一句话解释什么是递归。",
  "input": "",
  "output": "递归是函数在执行过程中调用自身的编程技巧，\n通常用于将复杂问题分解为同类的更小问题。"
}
{
  "instruction": "将以下代码从 Python 翻译为 Java",
  "input": "def add(a, b):\n    return a + b",
  "output": "public static int add(int a, int b) {\n    return a + b;\n}"
}
```

SFT 数据量通常在 1万~10万条（远小于预训练的万亿级），但质量要求极高——每条数据都由人工标注员精心编写。LIMA 论文证明仅 1000 条高质量数据就能显著提升模型对话能力；

SFT 的本质是行为模仿——让模型模仿人类专家的回答方式。它不改模型的底层知识（那些是预训练学的），而是教模型什么时候该用什么知识、以什么格式输出。SFT 后的模型已经能正常对话了，但还有一个问题：模型不知道什么是"好的回答"。它只会模仿训练数据中的回答风格，但不一定能产出人类真正偏好的内容。这就是 RLHF 要解决的

### 阶段三：RLHF / RLAIF——"对齐人类偏好"

RLHF（Reinforcement Learning from Human Feedback，人类反馈强化学习）是大模型训练的最后一步，也是让模型"好用"的关键一步。核心思想：用人类的偏好来训练一个奖励模型（Reward Model），然后用强化学习（PPO/DPO）优化大模型，让它生成人类更喜欢的回答

RLHF 三步流程:
- Step 1：训练奖励模型（RM），让人类标注员对模型生成的多个回答排序，用排序数据训练一个"打分器"（Reward Model）
- Step 2：PPO 强化学习，用 Reward Model 对模型输出打分，通过 PPO 算法优化模型参数，让模型生成高分回答
- Step 3：DPO（替代方案），Direct Preference Optimization——跳过 RM，直接用偏好数据优化模型。更简单稳定；

> DPO 逐渐取代 PPO 成为 RLHF 的首选方法。Llama 3、DeepSeek-V3、Qwen 2.5 都使用 DPO 或其变体。RLAIF 则用 AI 代替人类做偏好标注，降低成本

#### SFT vs RLHF：核心区别

| 维度 | SFT（监督微调） | RLHF（强化学习） |
| ---- | --------------- | --------------- |
| 训练目标 | 模仿标准答案（学到"怎么回答"） | 优化人类偏好（学到"什么回答更好"） |
| 数据形式 | 指令-回答对（有标准答案） | 偏好排序（回答A比回答B好，无标准答案） |
| 学习信号 | 交叉熵损失（逐Token对齐标准答案） | 奖励信号（整个回答的质量打分） |
| 数据量 | 1万~10万条 | 5万~50万条偏好对 |
| 能解决的问题 | 教模型理解指令、学会对话格式 | 提升回答质量、安全性、减少幻觉、对齐人类价值观 |
| 不能解决 | 无法教模型"什么是好的回答"（只能模仿） | 无法教模型新知识（只能优化已有能力的表达方式） |

一句话总结：SFT 教模型"怎么回答"（格式、风格、指令遵循），RLHF 教模型"怎么回答得更好"（质量、安全、人类偏好）。两者互补，缺一不可。SFT 是"学会说话"，RLHF 是"说得好听"。

## 3、微调技术与应用

### 3.1、微调策略

- 基于预训练模型的微调
- 基于特定数据集进行模型微调，包括数据准备、参数设置、训练过程
- 解决微调过程中过拟合、训练不收敛等常见问题的方法

### 3.2、轻量化微调技术详解

- Prompt Tuning、P-Tuning、Prefix Tuning
- LoRA、QLoRA

## 4、预训练模型

### 4.1、模型选择

在微调前，选择一个合适的基座模型非常重要

| 分类 | 标识 | 含义 | 示例 (模型名称) |
|------|------|------|----------------|
| **功能与任务类型** | -Base | 基础模型，未经过特定任务微调，提供原始能力（用于二次开发）。 | Qwen-14B-Base |
| | -Chat | 对话优化模型，支持交互式聊天、问答，针对对话生成任务微调。 | DeepSeek-LLM-7B-Chat |
| | -Instruct | 指令微调模型，擅长遵循具体任务指令（推理、生成、翻译等）。 | Qwen-3-0.6B-Instruct |
| | -Distill | 知识蒸馏模型，通过蒸馏技术压缩，模型更小、推理更高效。 | DeepSeek-R1-1.5B-Distill |
| | -Math | 专注数学推理任务，优化数值计算、公式解析、逻辑证明等能力。 | DeepSeek-Math-7B-Instruct |
| | -Coder | 针对代码生成、编程任务优化，支持代码补全、漏洞检测、算法实现等。 | DeepSeek-Coder-V2-16B |
| **多模态** | -VL | 视觉-语言多模态（Vision-Language），支持图文联合输入输出。 | Kimi-VL-A3B-Instruct |
| | -Video | 视频多模态模型，结合视频帧与文本进行交互。 | LLaVA-NEXT-Video-7B-Chat |
| | -Audio | 支持音频输入输出，涉及语音识别（ASR）或语音生成（TTS）。 | Qwen2-Audio-7B |
| **技术特性与优化** | -Int8/-Int4 | 权重量化为8位/4位，降低显存占用，提升推理速度（适合低资源设备）。 | Qwen2-VL-2B-Instruct-GPTQ-Int8 |
| | -AWQ/-GPTQ | 特定量化技术（自适应权重/GPTQ量化），优化低精度下的模型性能。 | Qwen2.5-VL-72B-Instruct-AWQ |
| | -MoE | 混合专家模型（Mixture of Experts），包含多个专用模块处理复杂任务。 | DeepSeek-MoE-16B-Chat |
| | -RL | 使用强化学习（Reinforcement Learning）优化，提升对话质量或任务响应。 | MiMo-7B-Instruct-RL |
| **版本与变体标识** | -v0.1/-v0.2 | 模型版本号，标识开发阶段（alpha/beta/正式版）。 | Mistral-7B-v0.1 |
| | -Pure | 纯净版模型，去除领域数据或保留原始能力，避免预训练偏差。 | Index-1.9B-Base |
| | -Character | 角色对话模型，专注角色扮演或特定人设（如虚拟助手、动漫角色）。 | Index-1.9B-Character-Chat |
| | -Long-Chat | 支持长上下文对话（通常>4k tokens），处理超长输入输出。 | Orion-14B-Long-Chat |
| **领域与应用标识** | -RAG | 检索增强生成模型，结合外部知识库检索与生成能力。 | Orion-14B-RAG-Chat |
| | -Chinese | 中文优化版本，支持中文分词、方言、拼音纠错等本土化能力。 | Llama-3-70B-Chinese-Chat |
| | -MT | 机器翻译专用模型，支持多语言翻译任务（如中英、英日互译）。 | BLOOMZ-7B1-mt |

## 5、LLM数据集

- [LLaMA Factory 微调教程：如何构建高质量数据集？](https://zhuanlan.zhihu.com/p/1916489160333714285)
- [easy-dataset：LLM数据集生成工具](https://github.com/ConardLi/easy-dataset)
- [LLMDataHub: Awesome Datasets for LLM Training](https://github.com/Zjh-819/LLMDataHub)
- [用于后期训练的数据集和工具的精选列表](https://github.com/mlabonne/llm-datasets)
- [论文：大语言模型训练数据](https://arxiv.org/pdf/2411.07715v1)
- [论文： Datasets for Large Language Models: A Comprehensive Survey](https://arxiv.org/pdf/2402.18041)
- [Toolkit for linearizing PDFs for LLM datasets/training](https://github.com/allenai/olmocr)
- [大语言模型高质量数据集汇总](https://github.com/ninehills/blog/blob/gh-pages/articles/129.md)

### 1、数据集格式

模型微调数据集无明确格式要求，一般在代码中抹除差异，将其转为格式化字符串数组。主流格式有 Alpaca 和 ShareGPT：
- Alpaca：结构简洁，适用于单轮任务、指令微调；
- ShareGPT：支持多轮对话与工具调用。

### 网页数据处理

[CCNet](https://arxiv.org/abs/1911.00359)、SlimPajama、MNBVC、RefineWeb

我已经看到了图片中的表格内容。以下是将图片内容转换为markdown格式的表格：

### 高质量数据集

#### 预训练数据集

| 高质量数据集（有中文）                                                                                  | 大小                            | 特点                          |
| -------------------------------------------------------------------------------------------- | ----------------------------- | --------------------------- |
| [IndustryCorpus2](https://huggingface.co/datasets/BAAI/IndustryCorpus2)                      | 1TB Chinese / 2.2TB English   | 进行行业分类（31个行业），并对数据质量评级。     |
| [Fineweb-Edu-Chinese-V2.1](https://huggingface.co/datasets/opencsg/Fineweb-Edu-Chinese-V2.1) | =1.5TBtokens                  | 有4.6B Tokens 高质量教育语料        |
| [m-a-p/Matrix](https://huggingface.co/datasets/m-a-p/Matrix)                                 | 4.69T tokens                  | 训练 MAP-Neo 模型的预训练数据集        |
| [Ultra-FineWeb](https://huggingface.co/datasets/openbmb/Ultra-FineWeb)                       | en 1T tokens / zh 120B tokens | 最新的，过滤的更好的数据集               |
| [opencsg/chinese-cosmopedia](https://huggingface.co/datasets/opencsg/chinese-cosmopedia)     | zh 60B tokens                 | 参考 CosMopedia 创建的中文合成预训练数据集 |

**数据处理工具**：
- https://github.com/huggingface/datatrove
- https://github.com/modelscope/data-juicer
- https://github.com/multimodal-art-projection/MAP-NEO/tree/main/Matrix
- https://github.com/OpenDCAI/DataFlow

#### SFT 数据集

| SFT 数据集                                                                                                                 | 大小   | 语言       | 特点                             |
| ----------------------------------------------------------------------------------------------------------------------- | ---- | -------- | ------------------------------ |
| [m-a-p/neo_sft_phase2](https://huggingface.co/datasets/m-a-p/neo_sft_phase2)                                            | 109k | 中英       | MAP-Neo SFT 阶段2 Chat 数据，质量不错。  |
| [OpenCoder-LLM/opc-sft-stage1](https://huggingface.co/datasets/OpenCoder-LLM/opc-sft-stage1)                            | 3.2M | 中英（中文较少） | 从多个数据集中过滤和合成而来，有通用指令，更关注代码类数据。 |
| [OpenCoder-LLM/opc-sft-stage2](https://huggingface.co/datasets/OpenCoder-LLM/opc-sft-stage2)                            | 436k | 英        | 高质量的代码类数据。                     |
| [BAAI/Infinity-Instruct](https://huggingface.co/datasets/BAAI/Infinity-Instruct)                                        | 7M   | 中英（中文较少） | 多个尺寸的指令和对话数据。                  |
| [hfl/ruozhiba_gpt4](https://huggingface.co/datasets/hfl/ruozhiba_gpt4)                                                  | 4.9k | 中        | 著名的弱智吧+GPT4回答，对模型的能力有提升。       |
| [Mxode/Chinese-Instruct](https://huggingface.co/datasets/Mxode/Chinese-Instruct)                                        | 485k | 中        | 从多个数据集中筛选的中文指令数据集，价值较高。        |
| [SmolLM Instruct Datasets](https://huggingface.co/collections/HuggingFaceTB/instruct-datasets-66c12756198f9d79f2a60550) | -    | 英        | 多个开源数据集。其中自我认知部分值得参考。          |
| [Magpie-Qwen2-Pro-200K-Chinese](https://huggingface.co/datasets/Magpie-Align/Magpie-Qwen2-Pro-200K-Chinese)             | 200k | 中        | 使用 MagPie 从 Qwen2-72B 中提取的指令集。 |
| [lenML/longwriter-6k-filtered](https://huggingface.co/datasets/lenML/longwriter-6k-filtered)                            | 666  | 英        | 长文本输出（写作）                      |
| [THUDM/LongAlign-10k](https://huggingface.co/datasets/THUDM/LongAlign-10k)                                              | 10k  | 中英       | 长文本输入                          |
| [opencsg/smoltalk-chinese](https://huggingface.co/datasets/opencsg/smoltalk-chinese)                                    | 700k | 中        | 参考 SmolTalk 数据集创建的中文数据集        |
- Yulan的[数据 Recipe](https://docs.google.com/spreadsheets/d/1YP8-loVUxgxo36UEpOwflR3GRHLieBnLlCy8g10g8RU/edit?gid=0#gid=0) 不错，详细说明了其数据来源，可参考。

#### 偏好数据集

| 偏好数据集                                                                                                          | 大小   | 语言  | 特点                                    |
| -------------------------------------------------------------------------------------------------------------- | ---- | --- | ------------------------------------- |
| [llamafactory/DPO-En-Zh-20k](https://huggingface.co/datasets/llamafactory/DPO-En-Zh-20k)                       | 20k  | 中英  | 多个来源整理，质量较高，中英各10k                    |
| [unalignment-toxic-dpo-v0.2-zh_cn](https://huggingface.co/datasets/tastypear/unalignment-toxic-dpo-v0.2-zh_cn) | 541  | 中   | 去除模型安全逻辑                              |
| [ultrafeedback_binarized](https://huggingface.co/datasets/HuggingFaceH4/ultrafeedback_binarized)               | 187k | 英   | 将 UltraFeedback改成二元偏好的数据集             |
| [opencsg/UltraFeedback-chinese](https://huggingface.co/datasets/opencsg/UltraFeedback-chinese)                 | 58k  | 中   | 多个中文资源库中收集了约58k条中文指令，使用DeepSeek V3 评分 |
 
#### 推理数据集

| 推理数据集                                                                                                                  | 类型  | 大小   | 语言  | 特点                            |
| ---------------------------------------------------------------------------------------------------------------------- | --- | ---- | --- | ----------------------------- |
| [m-a-p/COIG-Writer](https://huggingface.co/datasets/m-a-p/COIG-Writer)                                                 | SFT | 914  | 中   | 高质量中文创作与思考过程蒸馏数据集             |
| [INTELLECT-2-RL-Dataset](https://huggingface.co/datasets/PrimeIntellect/INTELLECT-2-RL-Dataset)                        | RL  | 285k | 英   | RL math/code 数据集带ground_truth |
| [open-thoughts/OpenThoughts3-1.2M](https://huggingface.co/datasets/open-thoughts/OpenThoughts3-1.2M)                      | SFT | 1M   | 英   | DeepSeek 蒸馏出的大量数据             |
| [Chinese-DeepSeek-R1-Distill-data-110k](https://huggingface.co/datasets/Congliu/Chinese-DeepSeek-R1-Distill-data-110k) | SFT | 110k | 中   | 中文的 DeepSeek 蒸馏推理数据集          |

#### 评测数据集

| 评测数据集                                                  | 类型            | 大小  | 语言  | 特点                        |
| ------------------------------------------------------ | ------------- | --- | --- | ------------------------- |
| LiveBench                                              | 综合（偏数学和代码）    |     | 英   | 定时更新的综合评测集，质量较高           |
| [AlignBench](https://github.com/THUDM/AlignBench) v1.1 | 多轮对话          | 683 | 中   | 中文对齐评测集，需要LLM作为裁判         |
| IFEval                                                 | 指令遵循          |     | 英   | 自动打分                      |
| 大海捞针                                                   | 长上下文          |     | 英   | 通过插入针的方法评测长上下文能力          |
| Arena-Hard                                             | 多轮对话          |     | 英   | Arena 中比较难的问题，需要 LLM 作为裁判 |
| BFCL v3                                                | 函数调用          |     | 英   | 比较全面的函数调用评测集              |
| MMLU-Redux                                             | 综合（世界知识）      |     | 英   | MMLU的增强版本                 |
| GPQA-Diamond                                           | 综合（世界知识、复杂推理） |     | 英   | GPQA 中比较难的问题（博士级别）        |
| AIME’24                                                | 数学推理          |     | 英   | 2024年的AIME数据集             |
| LiveCodeBench v5                                       | 代码生成          |     | 英   | 定时更新的代码生成评测集              |
| C-Eval                                                 | 综合（世界知识）      |     | 中   | 中文场景下的综合评测集，目前模型多过拟合。     |
| CMMLU                                                  | 综合（世界知识）      |     | 中   | 中文场景下的综合评测集，目前模型多过拟合。     |
| MATH-500                                               | 数学推理          |     | 英   | OpenAI 的MATH数据集           |
| AIME’25                                                | 数学推理          |     | 英   | 2025年的AIME数据              |
| RULER                                                  | 长上下文          |     | 英   | 评测模型上上下文的能力               |
 

#### 国外预训练语料库

| 语料库 | 大小 | 开源状态 | 开源协议 |
|--------|------|----------|----------|
| RedPajama-1T | 5TB | 开源 | Apache-2.0 |
| SlimPajama | 895 GB | 开源 | Apache 2.0 |
| RedPajama-V2 | 180TB | 开源 | Apache-2.0 |
| The Pile | 825.18 GB | 开源 | MIT |
| Refinedweb | 5T | 部分开源 | ODC-BY-1.0 |
| FineWeb | 44T | 开源 | ODC-BY-1.0 |
| TigerBot pretrain en\|zh | 51 GB\|55 GB | 部分开源 | Apache-2.0 |
| Dolma | 11.24 TB | 开源 | MR Agreement |
| C4 | 806.87 GB | 开源 | Apache-2.0 |
| MassiveText | 10.5 TB | 未开源 | - |
| ROOTS | 1.61 TB | 开源 | BLOOM Open-RAIL-M |
| OSCAR | 8.41 TB | 开源 | CC0 |
| OpenWebMath | 26 GB | 开源 | ODC-BY-1.0 |

#### 国内预训练语料库

| 语料库 | 大小 | 开源情况 | 开源协议 |
|--------|------|----------|----------|
| CLUECorpus2020 | 100GB | 开源 | MIT |
| WuDaoCorpora-Text | 5TB | 部分开源 | CC-BY-NC-ND-4.0 |
| CCI 1.0/2.0/3.0 | 100GB/500GB/1TB | 开源 | CC-BY-NC-ND-4.0 |
| WanJuanText-1.0 | 1.1 TB | 开源 | CC-BY-4.0 |
| MNBVC | 32.3TB | 开源 | MIT |
| ChineseWebText | 1.42TB | 开源 | - |
| SkyPile | 600GB | 开源 | Skywork Community License |

## 6、超参数

- 训练轮数（Epochs）：指遍历训练数据次数，少则不熟、多则过拟合；
- 学习率（Learning Rate）：决定参数调整幅度，大则进步快易走偏，小则稳定但慢；
- 批量大小（Batch Size）：是每次更新用的样本数，大则快而粗、小则慢而细。实际需调参验证，小白用默认即可

## 7、训练方法

- [Slime 是一个用于强化学习扩展的大型语言模型后培训框架](https://github.com/THUDM/slime)

## 指令微调

## RLHF：强化学习

- [OpenRLHF 是基于 Ray、vLLM、ZeRO-3 和 HuggingFace Transformers 构建的开源高性能 RLHF 框架](https://github.com/OpenRLHF/OpenRLHF)
- [字节 RLHF 开源工具](https://github.com/verl-project/verl)
- [RLHF的完整流程](https://mp.weixin.qq.com/s/wz2PXBl_pNcj8NWej14SMQ)

## 模型蒸馏

- [Minimind-2小时完全从0训练26M的小参数GPT](https://github.com/jingyaogong/minimind)

### 基本概念

蒸馏，本质上也是微调的一种类型；传统微调是为了让大模型获取一些私域知识，比如股票、医疗等等，这是让大模型的知识面增加了，但没有改变大模型的能力。  
模型蒸馏不是复制别人的模型参数，而是让一个小模型学习大模型的输出行为。大模型像老师，小模型像学生。老师不把脑子直接拆下来给学生，但学生可以通过老师的答案、解题过程、判断偏好，学会一套接近老师的答题方式。这就是蒸馏。

> 误区：蒸馏不是把大模型压缩一下，就变成小模型。它不是把 1000 亿参数模型直接压成 70 亿参数模型

![](../image/LLM-蒸馏-一般流程.png)

蒸馏的基本过程：
- 准备一批问题
- 让强模型回答这些问题
- 把强模型的答案整理成训练数据
- 用这些数据训练一个小模型
- 看小模型有没有学到强模型的能力

**所以蒸馏学的不是参数，而是行为**

### 蒸馏的价值

为什么做蒸馏？大模型太贵、太慢、太重。

但很多业务场景，其实不需要一个全能大模型。比如：
- 客服意图识别
- 文档分类
- Query 改写
- RAG 结果打分
- Agent 工具路由
- 简历字段抽取
- 内容安全审核

它只要在某个小任务上稳定、便宜、速度快。

蒸馏的价值：**把强模型在某个具体任务上的能力，迁移到一个更便宜、更快、更好部署的小模型里**

### 硬蒸馏和软蒸馏

硬蒸可以理解就是纯抄，软蒸还是比较有工程技术含量的

**硬蒸馏：只学最终答案。**
```
问题：Redis 为什么快？
老师答案：因为内存存储、单线程事件循环、IO 多路复用、数据结构高效。
学生模型只看到这个最终答案，然后学习怎么输出类似答案
```
这就是硬蒸。硬蒸的训练数据通常就是：
```
问题 -> 老师最终回答
```
它简单、便宜、最常见。  
特别是黑盒 API 场景，只能拿到模型输出文本，拿不到模型内部概率分布，所以现实中很多蒸馏都是硬蒸

**软蒸馏：不仅学答案，还学老师的判断分布**

软蒸馏学的是老师模型对多个答案的概率分布，所以信息更细。

但问题也很现实：软蒸通常需要拿到 logits 或概率分布，很多闭源 API 根本不给

**核心区别：**

硬蒸馏和软蒸馏：差别在老师给了多少信息

![](../image/LLM-蒸馏-软硬蒸馏区别.png)

### 白盒蒸馏和黑盒蒸馏

**白盒蒸馏**，意思是能看到老师模型内部的一些信息。比如：
- logits
- 概率分布
- 中间层表示
- attention 信息  
这种蒸馏更"正统"，信息量也更大。但它通常发生在自家模型体系里，或者开源模型上。

比如公司自己有一个 70B 模型，再训一个 7B 小模型，这就比较适合白盒蒸馏；

**黑盒蒸馏**，意思是你看不到模型内部，只能通过 API 问它问题，拿到回答，这就是大多数闭源模型 API 的情况。你不知道它内部参数，也拿不到 logits，只能看到它最终输出。

所以黑盒蒸馏常见做法是：
- 准备大量问题
- 调用强模型 API
- 收集输出
- 清洗成训练数据
- 拿去微调自己的小模型

黑盒蒸馏技术上不复杂，麻烦的是成本、质量、规模、合规。

### 蒸馏模型的方法

#### Response Distillation：学最终回答

最常见的方式，准备一批问题，让强模型回答，然后用这些问答对训练小模型，数据格式大概：
```json
{
  "instruction": "解释一下RAG为什么需要Embedding",
  "output": "Embedding的作用是把文本转成向量..."
}
```
很多垂直小模型，本质上就是：大量高质量指令数据 + SFT。  
缺点也明显：学生只学到了老师最后怎么答，不一定学到老师为什么这么答

#### CoT 蒸馏：学推理过程

CoT 就是 Chain of Thought，思维链。

普通蒸馏只学答案，CoT 蒸馏让老师模型把推理过程也写出来，不只回答答案，是让老师写
```
先判断题目问的是上下文窗口，不是训练数据。
再排除和RAG无关的选项。
所以答案是 B。
```
学生模型学到的就不只是结论，还有解题路径。这对数学、代码、复杂问答、面试题讲解都很有用。

但也有坑：老师的推理过程如果是错的，学生会把错误思路也学进去。所以 CoT 数据必须清洗。不是老师写得长，就一定好

#### Preference Distillation：学偏好判断

大模型不只是会回答，还会判断哪个回答更好，比如同一个问题有两个答案：
- 答案 A：说得很完整，但废话多
- 答案 B：更准确，更符合用户需求

老师模型可以判断 B 更好。学生模型就可以学习这种偏好。这类蒸馏常用于对齐，让小模型更像强模型一样判断"什么是好回答"

#### Self-Instruct：让强模型造训练题

还有一种常见玩法：让强模型自己生成题目、生成答案、生成变体。

比如你要训一个简历点评小模型，可以让强模型生成：
- 不同行业的简历片段
- 不同质量的项目描述
- 错误版本和优化版本
- 点评理由  
这样就能低成本扩充训练数据。但注意：强模型生成的数据，不等于高质量数据。生成数据很容易同质化，也容易带进模型自己的偏见和错误。

真正有价值的是：生成之后的筛选、去重、评测和人工抽检。

#### 领域蒸馏：只蒸一个小能力

应用开发者更应该关注的是：领域蒸馏。不是把一个通用大模型完整蒸出来，而是只蒸某个具体能力。比如：
- 只蒸"客服意图分类"
- 只蒸"代码评审建议"
- 只蒸"简历项目经历优化"
- 只蒸"RAG 检索结果排序"
- 只蒸"Agent 工具选择"

全量复刻一个强模型太难，但复刻它在一个小任务上的表现，现实很多。

### 蒸馏参数

蒸馏版本的参数量从 1.5B 到 70B 不等，比如以下几种变体：
```
DeepSeek-R1-Distill-Qwen-1.5B
DeepSeek-R1-Distill-Qwen-7B
DeepSeek-R1-Distill-Qwen-14B
DeepSeek-R1-Distill-Qwen-32B
DeepSeek-R1-Distill-Llama-8B
DeepSeek-R1-Distill-Llama-70B
```
- DeepSeek-R1 是主模型的名字；
- Distill 的中文含义是 “蒸馏”，代表这是一个蒸馏后的版本；
- 后面跟的名字是从哪个模型蒸馏来的版本；

例如 `DeepSeek-R1-Distill-Qwen-32B` 代表是基于阿里的开源大模型千问（Qwen）蒸馏而来；最后的参数量（如 671B、32B、1.5B）：表示模型中可训练参数的数量（“B” 代表 “Billion” ，即十亿。因此，671B、32B、1.5B 分别表示模型的参数量为 6710亿、320亿和15亿。），参数量越大，模型的表达能力和复杂度越高，但对硬件资源的需求也越高。

### 蒸馏和微调、量化、剪枝有什么区别？

**微调：** 让一个已有模型学习你的任务数据。比如你拿客服问答数据去训练一个模型，让它更懂你公司的客服场景。  
微调强调的是：**学任务数据。**  
解决的问题是：任务适配

**蒸馏：** 让学生模型学习老师模型的输出行为。老师可以是强模型，也可以是多个模型的集成。  
蒸馏强调的是：**学老师模型。**  
解决的问题是：能力迁移

**量化：** 降低模型参数的数值精度。比如从 FP16 变成 INT8、INT4，让模型占用显存更少、推理更快。  
量化强调的是：**降低计算和存储成本。**  
解决的问题是：降低精度

**剪枝：** 删掉模型里不重要的结构。比如删掉部分神经元、通道、层，让模型更小。  
剪枝强调的是：**减少模型结构规模。**  
解决的问题是：减少结构

这几个之间不是互斥的关系，经常组合使用
- 先蒸馏出一个小模型，再量化部署；
- 先用强模型生成领域数据，再 SFT 微调，再做量化上线

![](../image/LLM-蒸馏相关技术区别.png)

### 蒸馏应用场景

最核心的场景，就是降本增效，在 LLM 应用开发层面
- 降低 API 成本：强模型处理复杂问题，小模型处理常见问题
- 降低延迟：强模型输出慢，小模型输出快。对客服、搜索、推荐、实时交互类场景来说，延迟很关键
- 端侧部：手机、PC、本地设备，不可能都跑超大模型。端侧模型需要小、快、省资源。蒸馏就是把云端强模型的一部分能力迁移到端侧模型的一种方式
- 企业私有化部署
- 垂直领域小模型：比如医疗、法律、金融、教育、招聘
- RAG 系统里的辅助模型
- Agent 系统里的子任务模型

真正成熟的系统，不是所有请求都砸给最强模型，而是把不同难度的任务分给不同模型。


# 三、大模型应用开发

- [程序员的大模型全栈学习路线](https://github.com/youngyangyang04/llm-master)
- [Ragas：评估和优化大型语言模型（LLM）应用的终极工具包](https://github.com/vibrantlabsai/ragas)
- [动手学大模型应用开发](https://github.com/datawhalechina/llm-universe)
- [面向开发者的大模型](https://github.com/datawhalechina/llm-cookbook)

将开发以大语言模型为功能核心、通过大语言模型的强大理解能力和生成能力、结合特殊的数据或业务逻辑来提供独特功能的应用称为大模型开发；

将大模型作为一个调用工具，通过 Prompt Engineering、数据工程、业务逻辑分解等手段来充分发挥大模型能力，适配应用任务；

LLM的接口通常都遵循或类似于 OpenAI 的规范，在与大型模型交互时，除了控制模型输出随机性的参数外，最核心的参数只有两个：messages 和 tools：
- messages-大模型是怎么实现记忆的？messages是一个对话数组，其中角色主要有：
    - system：代表当前对话的系统指令，一般放提示词
    - user：用户指令
    - assistant：LLM的回复
- tools-是一个数组，包含了一堆工具集合，核心为工具的作用描述，和工具需要的参数

## 1、一般流程

![](../image/LLM-develop-procedure.png)

1. **确定目标**。首先需要确定开发的目标，即要开发的应用的应用场景、目标人群、核心价值。一般应先设定最小化目标，从构建一个 MVP（最小可行性产品）开始，逐步进行完善和优化。
2. **设计功能**。在确定开发目标后，需要设计本应用所要提供的功能，以及每一个功能的大体实现逻辑。首先要确定应用的核心功能，然后延展设计核心功能的上下游功能；例如，我们想打造一款个人知识库助手，那么核心功能就是结合个人知识库内容进行问题的回答，那么其上游功能的用户上传知识库、下游功能的用户手动纠正模型回答就是我们也必须要设计实现的子功能。
3. **搭建整体架构**。绝大部分大模型应用都是采用的特定数据库 + Prompt + 通用大模型的架构。需要针对我们所设计的功能，搭建项目的整体架构，实现从用户输入到应用输出的全流程贯通。一般来说，推荐基于 LangChain 框架进行开发。LangChain 提供了 Chain、Tool 等架构的实现，可以基于 LangChain 进行个性化定制，实现从用户输入到数据库再到大模型最后输出的整体架构连接。
4. **搭建数据库**。个性化大模型应用需要有个性化数据库进行支撑。由于大模型应用需要进行向量语义检索，一般使用诸如 Chroma 的向量数据库。在该步骤中，我们需要收集数据并进行预处理，再向量化存储到数据库中。数据预处理一般包括从多种格式向纯文本的转化，例如 PDF、MarkDown、HTML、音视频等，以及对错误数据、异常数据、脏数据进行清洗。完成预处理后，需要进行切片、向量化构建出个性化数据库。
5. **Prompt Engineering**。优质的 Prompt 对大模型能力具有极大影响，需要逐步迭代构建优质的 Prompt Engineering 来提升应用性能。在该步中，我们首先应该明确 Prompt 设计的一般原则及技巧，构建出一个来源于实际业务的小型验证集，基于小型验证集设计满足基本要求、具备基本能力的 Prompt。
6. **验证迭代**。验证迭代在大模型开发中是极其重要的一步，一般指通过不断发现 Bad Case 并针对性改进 Prompt Engineering 来提升系统效果、应对边界情况。在完成上一步的初始化 Prompt 设计后，我们应该进行实际业务测试，探讨边界情况，找到 Bad Case，并针对性分析 Prompt 存在的问题，从而不断迭代优化，直到达到一个较为稳定、可以基本实现目标的 Prompt 版本。
7. **前后端搭建**。完成 Prompt Engineering 及其迭代优化之后，就完成了应用的核心功能，可以充分发挥大语言模型的强大能力。接下来需要搭建前后端，设计产品页面，让我们的应用能够上线成为产品。
8. **体验优化**。在完成前后端搭建之后，应用就可以上线体验了。接下来就需要进行长期的用户体验跟踪，记录 Bad Case 与用户负反馈，再针对性进行优化即可。

## 完整流程

![](../image/LLM-应用完整流程.png)

## 大模型数据工程

- [大模型数据工程：架构、算法](https://github.com/datascale-ai/data_engineering_book/)

# 四、向量-Embedding

- [向量数据量](../../数据库/向量数据库.md)

## 词向量与向量

在机器学习和自然语言处理（NLP）中，词向量（word embedding）是一种以单词为单位将每个单词转化为实数向量的技术

embedding是将数据对象(如文本)映射到固定大小的连续一维数字数组(向量空间)的技术。向量空间通常具有几百到几千的维度,每个维度代表某个语义特征或属性

## [向量数据库](../../数据库/向量数据库.md)

向量数据库是用于高效计算和管理大量向量数据的解决方案。向量数据库是一种专门用于存储和检索向量数据（embedding）的数据库系统。它与传统的基于关系模型的数据库不同，它主要关注的是向量数据的特性和相似性。

在向量数据库中，数据被表示为向量形式，每个向量代表一个数据项。这些向量可以是数字、文本、图像或其他类型的数据。向量数据库使用高效的索引和查询算法来加速向量数据的存储和检索过程。

向量数据库中的数据以向量作为基本单位，对向量进行存储、处理及检索。向量数据库通过计算与目标向量的余弦距离、点积等获取与目标向量的相似度。当处理大量甚至海量的向量数据时，向量数据库索引和查询算法的效率明显高于传统数据库

向量数据库有很多种，比如 Pinecone、Chroma 和 Qdrant，有些是收费的，有些则是开源的；

向量之间的比较通常基于向量的距离或者相似度。在高维空间中，常用的向量距离或相似度计算方法有欧氏距离和余弦相似度。
- **欧氏距离**：这是最直接的距离度量方式，就像在二维平面上测量两点之间的直线距离那样。在高维空间中，两个向量的欧氏距离就是各个对应维度差的平方和的平方根。
- **余弦相似度**：在很多情况下，更关心向量的方向而不是它的大小。例如在文本处理中，一个词的向量可能会因为文本长度的不同，而在大小上有很大的差距，但方向更能反映其语义。余弦相似度就是度量向量之间方向的相似性，它的值范围在 -1 到 1 之间，值越接近 1，表示两个向量的方向越相似。

那么到底什么时候选择欧式距离，什么时候选择余弦相似度呢？简单来说，关心数量等大小差异时用欧氏距离，关心文本等语义差异时用余弦相似度。
- 欧氏距离度量的是**绝对距离**，它能很好地反映出向量的绝对差异。当我们关心数据的绝对大小，例如在物品推荐系统中，用户的购买量可能反映他们的偏好强度，此时可以考虑使用欧氏距离。同样，在数据集中各个向量的大小相似，且数据分布大致均匀时，使用欧氏距离也比较适合。
- 余弦相似度度量的是**方向的相似性**，它更关心的是两个向量的角度差异，而不是它们的大小差异。在处理文本数据或者其他高维稀疏数据的时候，余弦相似度特别有用。比如在信息检索和文本分类等任务中，文本数据往往被表示为高维的词向量，词向量的方向更能反映其语义相似性，此时可以使用余弦相似度。

## [向量索引算法](https://javaguide.cn/ai/rag/rag-vector-store.html)

- [向量检索与 RAG 实践：技术、实现与应用](https://github.com/datawhalechina/what-is-vs)

ANN 近似检索：向量数据库专为最近邻搜索（ANN, Approximate Nearest Neighbor）设计，通过图导航或空间划分大幅减少距离计算次数，将检索延迟降至毫秒级

1. **精确最近邻（Exact Nearest Neighbor, ENN）算法**
- 目标：保证 **100%** 找到最相似的那个向量。
- 代表：像 KD-Tree、VP-Tree 这类传统的空间树结构。
- 问题：它们在低维空间（比如 10 维以内）效果很好，但在 AI 领域动辄几百上千维的高维空间中，它们的性能会急剧下降，遭遇维度灾难，最终退化成和暴力搜索差不多的效率。

2. **近似最近邻（Approximate Nearest Neighbor, ANN）**算法
- 目标：这是现代向量检索的核心。它做出了一个非常聪明的工程权衡：放弃 **100%** 的准确性，换取查询速度几个数量级的提升。它不保证一定能找到那个最相似的，但能保证以极大概率（比如 99%）找到的向量，也已经足够相似了。
- 代表：这类算法是现在的主流，主要有三大流派：
  - 基于图的（Graph-based）：如 HNSW。它把向量组织成一个复杂的多层网络图，查询时像导航一样在图上行走，速度极快，召回率非常高，是目前综合表现最好的算法之一。
  - 基于量化的（Quantization-based）：如 IVF_PQ。它通过聚类和压缩技术，把海量向量压缩成很小的数据，极大地降低了内存占用，非常适合超大规模的场景。
  - 基于哈希的（Hashing-based）：如 LSH。它通过特殊的哈希函数，让相似的向量有很大概率落入同一个哈希桶，从而缩小搜索范围。

核心思路是用空间换时间，通过提前构建索引结构，让检索的时候不需要遍历所有向量

### HNSW

你可以把它理解成「在一栋大楼里找人」。想象你要在一栋 50 层的大楼里找一个叫「张三」的人。如果一层一层、一间一间地找，得找到什么时候？但如果大楼有一个智能导航系统，先告诉你在第 30 层，再告诉你在 3012 房间，几步就找到了。

HNSW 就是给所有向量建了这么一个「多层导航图」，从粗到细、层层缩小范围，几跳就能定位到目标。这种方式查询速度极快（毫秒级），召回率也高，是目前大多数向量数据库的默认选择，HNSW 在检索速度、召回率和内存占用之间取得了最佳平衡；

HNSW 的本质是近似最近邻（ANN）算法，意味着它为了追求极致速度，无法保证 100% 的召回率。但在实践中，通过调整参数，召回率可以达到 99% 以上，对于 RAG 应用完全足够。

HNSW 搜索使用贪心最佳优先搜索 + 优先级队列

调优参数：
- m：每个节点的最大连接数。m 值越大，图越密集，召回率越高，但会增加构建时间和内存消耗。
- ef_construction：索引构建时的搜索范围。该值越大，索引质量越高，但构建越慢。
- ef_search：查询时的搜索范围。这是最重要的运行时参数，直接影响查询速度和召回率的平衡。

HNSW 是非常耗内存的索引。如果未来数据规模增长到千万甚至亿级，或者对写入吞吐量有更高要求，HNSW 的内存占用和构建成本可能成为瓶颈。届时可以考虑切换到 IVFFLAT 索引。IVFFLAT 基于倒排索引思想，通过将向量空间聚类成多个桶来缩小搜索范围。或者引入 Milvus 等专业向量数据库，它们在分布式、大规模场景下提供更专业的解决方案

HNSW 是用空间换时间——构建图需要额外内存，但搜索从 O(n) 降到 O(log n)

### IVF

核心思想是「先分区域再搜索」。就好比快递分拣中心不会一个一个找包裹，而是先把包裹按地区分成几堆（华东堆、华南堆、华北堆），找到上海来的包裹就只去「华东堆」里翻就行了。

IVF 也是这样，先把所有向量按相似度聚成若干个「桶」，查询的时候先判断目标最可能在哪几个桶里，然后只在这几个桶内搜索，不用遍历全部向量。它的好处是内存效率高，适合超大规模数据，但因为只搜索部分桶，所以会损失一点召回率

### PQ

核心是「压缩存储」。你想象一下，如果每个向量的信息量很大，存起来特别占内存怎么办？PQ 的做法是把一个完整的向量切成几段，每段做一个「简化版」的表示，就像把一张高清照片压缩成缩略图，虽然细节丢了，但关键特征还在。这样每个向量只需要很少的字节就能存，在内存有限的场景下特别实用。

通常 PQ 会和 IVF 结合使用，先分桶再压缩，兼顾速度和内存。

### 主流算法

| 算法名称 | 原理机制 | 核心优势 | 主要劣势 | 适用数据规模 |
| --- | --- | --- | --- | --- |
| **Flat（暴力搜索）** | 遍历所有向量计算距离 | 100% 准确无损 | O(n) 复杂度，查询极慢 | < 10 万 |
| **HNSW（图索引）** | 分层导航的小世界图 | 查询极快，召回率极高 | 内存消耗巨大，构建耗时 | 10 万 - 1000 万 |
| **IVFFLAT（倒排聚类）** | 聚类 + 倒排索引桶 | 内存效率高，构建快 | 需前置训练，召回率略低 | 1000 万 - 1 亿 |
| **IVF-PQ（乘积量化）** | 聚类 + 向量极致压缩 | 支持海量数据，开销极低 | 精度损失较大 | > 1 亿 |
| **IVF_RABITQ** | 聚类 + 随机旋转比特量化 | 内存占用极低，召回率优于 PQ | 较新算法，生态支持有限 | > 1 亿 |

## Embedding 思路

### Word2Vec

它的核心思想来自一个语言学假说：「上下文相似的词，语义也相似」。也就是说，如果两个词经常出现在相似的上下文中，那它们的意思可能差不多

Word2Vec 有两种训练方式：
- CBOW（连续词袋模型）：用上下文来预测中间的词。比如给你「今天___很好」，让你猜空格处是什么词。
- Skip-Gram（跳字模型）：用一个词来预测它的上下文。比如给你「天气」，让你猜它周围可能出现哪些词。

但 Word2Vec 有一个根本性的缺陷：它给每个词只生成一个固定的向量

### BERT

它用 Transformer 的自注意力机制替代了传统的循环神经网络，实现了真正的双向上下文理解。

BERT 和 Word2Vec 最大的区别是：**同一个词在不同语境下会生成不同的向量。**

BERT 的预训练方式也很有意思：
- MLM（遮盖语言模型）：随机遮盖 15% 的词，让模型通过上下文来预测被遮盖的词。这强迫模型学会理解上下文。
- NSP（下一句预测）：给模型两句话，让它判断第二句是否是第一句的下一句。这帮助模型学会理解句子之间的关系。

但 BERT 也有局限：早期版本的上下文窗口只有 512 tokens，对于长文档处理能力有限。而且 BERT 是一个通用的语言理解模型，并不是专门为「检索」这个任务设计的，所以在 RAG 场景下的检索效果还有提升空间

### [BGE-M3](https://github.com/FlagOpen/FlagEmbedding)

BGE (BAAI General Embedding) 专注于检索增强llm领域，目前包括以下项目

BGE-M3 是 2023 年发布的一个里程碑模型，它的「M3」代表三个多：
- Multi-Granularity（多粒度）：能处理句子、段落、篇章、文档等不同粒度的输入，最大支持 8192 tokens。
- Multi-Functionality（多功能）：一站式集成稠密检索、稀疏检索和多向量检索三种能力，一次推理就能得到三种输出。
- Multi-Language（多语言）：支持 100 多种语言。

BGE-M3 为什么能同时支持三种检索？因为它不仅能生成稠密向量（用于语义检索），还能通过线性变换生成稀疏向量（用于关键词匹配），还能生成多向量表示（用于更精细的匹配）。这在混合检索场景中非常有用

### Open AI text-embedding

### 基于大模型的 Embedding

代表性的包括 LLM2Vec、Qwen3-Embedding、Seed1.5-Embedding（字节跳动）等，核心思路是：大模型有远超传统编码器模型的语义理解能力，如果能把这种能力迁移到 Embedding 生成上，效果会有质的飞跃

## Embedding模型

- [关于 embedding 模型](https://zhuanlan.zhihu.com/p/29949362142)
- [Embedding 模型排行榜](https://huggingface.co/spaces/mteb/leaderboard)

### 模型训练

现代嵌入模型的核心通常是 Transformer 的编码器（Encoder）部分，BERT 就是其中的典型代表。它通过堆叠多个 Transformer Encoder 层来构建一个深度的双向表示学习网络

#### 主要训练任务

BERT 的成功很大程度上归功于 自监督学习 策略，它允许模型从海量的、无标注的文本数据中学习知识。

**任务一：掩码语言模型 (Masked Language Model, MLM)**
- **过程**：
    - 随机地将输入句子中 15% 的词元（Token）替换为一个特殊的 `[MASK]` 标记。
    - 让模型去预测这些被遮盖住的原始词元是什么。
- **目标**：通过这个任务，模型被迫学习每个词元与其上下文之间的关系，从而掌握深层次的语境语义。

**任务二：下一句预测 (Next Sentence Prediction, NSP)**
- **过程**：
    - 构造训练样本，每个样本包含两个句子 A 和 B。
    - 其中 50% 的样本，B 是 A 的真实下一句（IsNext）；另外 50% 的样本，B 是从语料库中随机抽取的句子（NotNext）。
    - 让模型判断 B 是否是 A 的下一句。
- **目标**：这个任务让模型学习句子与句子之间的逻辑关系、连贯性和主题相关性。
- **重要说明**：后续的研究（如 RoBERTa）发现[^2]，NSP 任务可能过于简单，甚至会损害模型性能。因此，许多现代的预训练模型（如 RoBERTa、SBERT）在预训练阶段移除了 NSP。

### 调用 Embedding 模型

```py
from openai import OpenAI
# 指向 Ollama 的 API 端点
client = OpenAI(
    base_url='http://localhost:11434/v1',
    api_key='ollama'  # Ollama 不需要真实的 API key，但必须提供一个值
)
def openai_embedding(text: str, model: str=None):
    # ollama 部署的 qwen3 模型
    if model is None:
        model="qwen3-embedding:8b"
    resp = client.embeddings.create(
        input=text,
        model=model
    )
    return resp
response = openai_embedding(text='要生成 embedding 的输入文本，字符串形式。')
```

### Embedding选型

- 中文为主 → BGE 系列(BAAI 北京智源),中文语义理解显著优于 OpenAI 模型
- 成本敏感 → 本地模型(bge / MiniLM),零 API 费用,但需要 GPU 或 CPU 推理
- 追求最高质量 → OpenAI text-embedding-3-large,MTEB 排行榜领先
- 平衡成本与质量 → OpenAI text-embedding-3-small,性价比最优

# [RSI](https://mp.weixin.qq.com/s/rlfTKyWhALsNONhAwGih1A)

递归自我改进（Recursive Self-Improvement，RSI）

# 学习资料

## 入门学习

- [带你系统性学习大语言模型](https://datawhalechina.github.io/diy-llm/)
- [入门AI/LLM大模型的逐步指南](https://github.com/Hoper-J/AI-Guide-and-Demos-zh_CN)
- [可视化讲解大模型](https://jalammar.github.io/)
- [从零开始的大语言模型原理与实践教程](https://github.com/datawhalechina/happy-llm)
- [开源大模型指南](https://github.com/datawhalechina/self-llm)
- [每个人都能看懂的大模型知识分享](https://github.com/luhengshiwo/LLMForEverybody)
- [大模型相关技术原理以及实战经验](https://github.com/liguodongiot/llm-action)
- [动手学大模型](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models)-[中文本](https://github.com/bbruceyuan/Hands-On-Large-Language-Models-CN)
- [《动手学大模型》系列编程实践教程](https://github.com/Lordog/dive-into-llms)
- [OpenBMB大模型公开课](https://openbmb.cn/community/course)

## 深入学习

- [从 NLP 到 LLM 的算法全栈教程](https://github.com/datawhalechina/base-llm)
- [图解大模型算法：系统讲解大模型、强化学习](https://github.com/changyeyu/LLM-RL-Visualized)
- [大模型理论基础](https://datawhalechina.github.io/so-large-lm/#/)
- [大模型基础](https://github.com/ZJU-LLMs/Foundations-of-LLMs)
- [LLM基础、模型构建和应用部署](https://github.com/mlabonne/llm-course)
- [从头开始构建的轻量级 vLLM 实现](https://github.com/GeeeekExplorer/nano-vllm)
- [nano-vllm源码解析](https://mp.weixin.qq.com/s/nE_Pfrx2zzbCbakA_SP4_A)
- [论文：Foundation of Large Language Models](https://arxiv.org/pdf/2501.09223)
- [Implement a ChatGPT-like LLM in PyTorch from scratch, step by step](https://github.com/rasbt/LLMs-from-scratch)
- [深入理解 AI Infra：量化分析与系统设计](https://github.com/bojieli/ai-infra-book)

# 参考资料

- [人工智能模型数据库](https://github.com/anomalyco/models.dev)
- [LLM Leaderboards-大模型评估排行榜](https://scale.com/leaderboard)
- [ChatGPT 替代品，可以在您的电脑上 100% 离线运行](https://github.com/menloresearch/jan)
- [BCEmbedding: Bilingual and Crosslingual Embedding for RAG](https://github.com/netease-youdao/BCEmbedding)
- [LangExtract：轻量却强大的结构化信息提取神器](https://github.com/google/langextract)
- [Dolphin: Document Image Parsing via Heterogeneous Anchor Prompting](https://github.com/bytedance/Dolphin)
- [从命令行访问大型语言模型](https://github.com/simonw/llm)
- [大型语言模型的结构化输出](https://github.com/dottxt-ai/outlines)
- [LLM Council](https://github.com/karpathy/llm-council)
- [从零开发大模型](https://mp.weixin.qq.com/s/wcjYPzPq-lADvz-TeKZ7VQ)
