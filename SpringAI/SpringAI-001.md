---
layout: default
title: Spring AI 入门
parent: Spring AI
has_children: true
nav_order: 700
---


Here are commonly used Spring AI examples .
{: .fs-6 .fw-300 }


## Table of contents
{: .no_toc .text-delta }


## 什么是Spring AI

Spring AI 不是 AI 大模型，它只是为 Java 集成各个大模型提供了一个抽象。

Spring AI 的核心是解决 AI 集成的各种挑战，将企业数据和 API 与 AI 大模型联系起来，通过 Spring AI，我们可以在 Java/Spring 应用中更方便快捷地使用 AI 聊天、图片生成、语音识别等功能。

Spring AI 集成了各种 AI 相关的 API，比如 OpenAI、Azure AI、Hugging Face、DeepSeek 等，它的目标是提供一致性的 API，隐藏底层模型的实现细节，让开发者可以用最少的代码调用各种 AI 服务。

Spring AI 官方网站：

    https://spring.io/projects/spring-ai

##  Spring AI 的主要功能

- 跨 AI 提供商的可移植 API 支持，包括同步 API 和流式 API 选项。此外，还提供特定于模型的功能访问。
- 支持所有主流 AI 模型提供商，如 Anthropic、OpenAI、Microsoft、Amazon、Google 和 Ollama，支持的模型类型包括：
  - Chat Completion（聊天补全）
  - Embedding（向量嵌入）
  - Text to Image（文生图）
  - Audio Transcription（音频转录）
  - Text to Speech（文本转语音）
  -  Moderation（内容审核）
- AI 模型输出到 POJO 的映射。
- 支持所有主要的矢量数据库提供商 ，例如 Apache Cassandra、Azure Vector Search、Chroma、Milvus、MongoDB Atlas、Neo4j、Oracle、PostgreSQL/PGVector、PineCone、Qdrant、Redis 和 Weaviate 。
- 跨 Vector Store 提供商的可移植 API，包括一种新颖的类似 SQL 的元数据过滤器 API 。
- 工具/功能调用 - 允许模型请求执行客户端工具和功能，从而根据需要访问必要的实时信息。
- 可观察性 ——提供对 AI 相关操作的洞察。
- 用于数据工程的文档注入 ETL 框架 。
- AI 模型评估 - 用于帮助评估生成的内容并防止幻觉反应的实用程序。
- 提供 AI 模型和 Vector Stores 的 Spring Boot 自动配置及 Starters。
- ChatClient API - 用于与 AI 聊天模型通信的流畅 API，惯用语类似于 WebClient 和 RestClient API。
- Advisors API - 封装重复的生成式 AI 模式，转换发送到和来自语言模型的数据 (LLMs)，并提供跨各种模型和用例的可移植性。
- 支持聊天对话记忆和检索增强生成 (RAG) 。

## Spring AI 集成大模型流程

![](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/20250211160309038.png)

目前，Spring AI 支持的 AI 平台包括：

    OpenAI (ChatGPT)
    Azure OpenAI
    Hugging Face
    DeepSeek
    ...

在最新的 Spring AI 版本中，DeepSeek 大模型被正式加入进来，我们可以用 Spring AI 直接访问 DeepSeek 的大模型服务。

根据输入和输出类型可以对几种模型进行了分类：

![按输入输出类型进行模型分类](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/20250410160255544.jpg)

## 小结

Spring AI 作为 Spring 生态系统中的一项新兴技术，正在逐步改变 Java 开发者与 AI 大模型的交互方式。

通过 Spring AI，我们不仅能轻松接入如 OpenAI、Azure AI、Hugging Face 等主流平台的 API，还能在 Spring Boot 项目中便捷地集成各种强大的 AI 功能。

无论是聊天生成、图像生成，还是语音识别、内容审核，Spring AI 提供的统一接口和简洁的配置，极大降低了 AI 服务的接入难度。

另外，Spring AI 还支持目前热火朝天的 MCP 协议。

通过 Spring AI 和 MCP 协议，我们能够更加高效、灵活地实现 AI 的应用场景，推动后端与大模型的深度融合。随着 DeepSeek 等大模型的加入，Spring AI 的能力不断扩展，成为开发者接入 AI 大模型的重要工具。


## Spring AI 常用术语介绍

### LLM / Models（大模型）

LLM 是 Large Language Model 的缩写，中文翻译为：大语言模型，它是基于深度学习、使用大规模语料训练出的自然语言处理模型，具备强大的语言理解、生成、对话、推理和知识表达能力。

说白了，LLM 就是具备语言理解与生成能力的超大规模神经网络模型。

LLM 它具备以下核心能力：

    超大参数
    预训练 + 微调
    语言理解与生成
    上下文感知强
    上下文记忆
    多模态能力
    可指令控制
    ...

总之，有了 LLM，才推动了 AIGC、RAG、Agent 等智能应用的落地。

AI 模型种类可多了，每种都针对特定的用途量身定制。

像 GPT 这类模型最牛的地方，就是它「预训练」的特性，你看 GPT 里的那个 “P”，全称是 “预训练”（Pre-trained）。这波操作直接把 AI 变成了一个通用开发工具，就算你没有机器学习或模型训练的知识，上手也能用，简直不要太爽。

虽然 OpenAI & ChatGPT 凭借它那超强的文本生成能力，把用户圈得死死的，但其实还有很多模型和公司，包括国内的也是，五花八门，OpenAI 的护城河并没有那么深。

在 ChatGPT 火起来之前，大家还在着迷于像 Midjourney 和 Stable Diffusion 这种能把文字变成图像的神器呢。

下面这张表，就按输入和输出类型，把几个主流模型做了分类：

![主流模型分类](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/20260104195333240.jpg)

Spring AI 现在支持能处理文本、图像和音频输入输出的模型。

前面表格最后一行，输入是文本、输出是数字的，大家更熟悉的说法叫 “文本嵌入”，其实就是 AI 模型内部用的数据结构。

Spring AI 也支持嵌入功能，能帮你玩出更多高级操作。

### AIGC（人工智能生成内容）

AIGC 全称是 AI-Generated Content（人工智能生成内容），是指通过人工智能技术自动生成各种类型的内容，如：文本、图像、音频、视频、代码等。

AIGC 的核心特点：

- 自动化生成：由 AI 模型自动生成内容，几乎不需要人工参与。 
- 多模态能力：支持文本、图片、音频、视频、3D 等多种内容形态。 
- 高效率高产出：相比人工创作，速度更快、成本更低、可以批量生成。 
- 个性化与定制化：根据用户输入或上下文，生成个性化内容。 
- 可编程性强：通过 API、Prompt 工程等方式集成进应用系统。

常见应用场景：

（1）文本生成：AI 对话、AI 写作助手、摘要生成、产品文案生成
（2）图像生成：Midjourney、DALL·E、文生图
（3）音乐/音频/语音：AI 作曲、语音合成、数字人主播、播报系统
（4）视频/影像/漫剧： AI 虚拟主播、视频解说自动生成、AI 换脸
（5）代码生成Copilot、Cursor、AI 编程助手

### Tokens（词元）

Token 就是 AI 模型运作的基础单元，说白了，模型处理输入的时候，会把文字拆成一个个 Token，输出的时候再把 Token 重新拼回成文字。

每个具体的模型对应的 token 又不一样，OpenAI 可以使用官方的计算：

> https://platform.openai.com/tokenizer

在用 AI 大模型的 API 时，你花多少钱，完全看用了多少个 Tokens，不管是输入还是输出，都会算进总 Token 数里，这个不同的大模型有不同的计费标准。目前按Token用量计算费用，那么使用Token就等于花钱。

另外，大模型一般也会有 Tokens 限制，这会限制单次 API 调用能处理的文本量，这个限制一般被称为 “上下文窗口”，超过这个范围的文本，大模型是不能处理的。

比如说，GPT-3 也就 4K 的 Token 限制，GPT-4 倒是能支持像 8K、16K、32K 这些，GPT-5 能支持最大 128K 的 Tokens，模型越高级，能支持的就越大。

也就是说，“上下文窗口” 越大，能处理的文本量越多，大模型的处理能力也就越强。

### Prompts（提示词）

提示词是语言输入的基础，它能引导 AI 模型输出你想要的结果。

提示词可不只是个普通字符串，它背后藏着大讲究，一个提示词里面可能有多个文本输入，每个输入都会被分配一个角色。

比如：

    有 system 角色，它告诉模型该怎么表现，还设定了交互的上下文；
    另外还有 user 角色，也就是用户输入的内容。

写好提示词，说它是门艺术，也可以说是个技术活。 和AI大模型交互方式的重要性，已经让“Prompt Engineering（提示词工程）” 成了一个专业领域，现在越来越多的提示词技巧也被挖掘出来了，专门用来提升提示词的效果。

### Prompt Templates（提示词模板）

写出有效的提示词，关键在于先搞清楚请求的背景，然后把请求里的一些部分替换成用户输入的具体内容。

这个过程会用到传统的基于文本的模板引擎来创建和管理提示词。Spring AI 为了达到这个目的，它采用了开源库 StringTemplate。

StringTemplate 介绍：

网址：https://www.stringtemplate.org/

StringTemplate 是一个 Java 模板引擎（还支持 C#、Objective-C、JavaScript、Scala 等语言），专门用来生成源代码、网页、邮件，或者任何格式化的文本输出。

这玩意儿在代码生成、多套网站皮肤，还有国际化/本地化方面特别在行。

而且，它还是 ANTLR 的核心引擎，稳得一批。

比如说，我们来看看这个简单的提示词模板：

用 {language} 写一个关于 {name} 的算法。

在 Spring AI 里，Prompt 模板就像是 Spring MVC 架构里的 “View” 一样。

比如你可以传进去一个模型对象： java.util.Map ，里面的参数用来填充模板里的占位符，最后渲染出来的字符串，就变成了传给 AI 模型的完整提示词内容。

另外，给大模型的提示词数据格式可以许多形式，一开始就是简单的字符串，现在都进化成多条消息了，每条消息里的每个字符串都代表模型的一个不同角色。


### 投喂数据

AI 大模型输出的信息一般都是预训练的，所以它都是过时的信息，比如 GPT 3.5/4.0 的训练数据只到 2021 年 9 月，如果你去问这个时间段之后的数据，它就直接说不知道。

那怎么能让 AI 大模型输出它没学过的信息呢？

比如让 AI 模型用上你的数据？

目前有以下 3 种方法可以搞定。
 - Fine Tuning（微调）
 - Prompt Stuffing（提示词填充）
 - Tool Calling（工具调用）

### Fine Tuning（微调）

微调这是一项传统的机器学习技术，通过调整模型和改变其内部权重来实现定制。

不过，即使对机器学习专家来说，这个过程也是有挑战性的，而且像 GPT 这样规模巨大的模型，微调起来特别吃资源。更麻烦的是，有些模型甚至根本不提供这个功能。


### Prompt Stuffing（提示词填充）

说白了，Prompt Stuffing 就是把你的数据直接塞进给模型的提示词里，毕竟模型的 Tokens 有上限，得用点技巧，把关键信息塞进它的上下文窗口里。

Spring AI 就可以轻松实现 Prompt Stuffing（提示词填充），比如常说的 RAG，它是为了解决 Prompt Stuffing 不可控问题而出现的解决方案。

### RAG（检索增强生成）

RAG：Retrieval Augmented Generation，即：检索增强生成，它是一种能够有效克服大型语言模型在处理长篇内容、事实准确性以及情境感知方面所存在的局限性的技术。

检索增强生成（RAG）是一种能够提高生成式 AI 应用所生成答案的质量和相关性的技术。

它的工作原理是将大语言模型（LLM）的预训练知识与外部资源关联起来。具体而言，这些外部资源经过分段处理，在向量数据库中建立索引，并作为参考资料供大语言模型提取信息，从而生成更精准的回答。

RAG 非常有用，它能够指示大语言模型从您选择的一个或多个事实来源中检索特定的最新信息。 这些来源可以包括数据存储库、文本集合以及现有文档。

采用 RAG 可节省成本，因为它能够提供定制体验，而不会产生模型训练和微调费用。它还可以在查询大语言模型时仅发送最相关的信息（而非冗长的文档），从而有效节省资源。

RAG过程包括三个主要阶段：数据准备、检索和生成。

**第 1 步：数据准备（用于检索）**

源文档和加载文档：识别并获取要与 LLM 共享的源文档，并确保这些文档采用 LLM 能够理解的格式，通常是文本文件、数据库表或 PDF 格式。无论源格式如何，每个文档都需要先转换为文本文件，然后才能嵌入到向量数据库中。此过程也称为 ETL 阶段，即提取、转换和加载。ETL 可确保对原始数据进行清理和整理，使其为存储、分析和机器学习做好准备。Docloling 等工具可通过将文档转化为结构化数据，在这一过程中发挥重要作用。

转换：通过“文本分割”或“分块”处理文档，以便模型进行检索。这意味着对更新后的文档进行解析，然后根据不同的特征以目录的形式将其编入相关的“块”。例如，按段落编排的文档可能比按表格和图表编排的文档更便于模型进行搜索和检索。

您可以基于语义、句子、词元、格式、HTML 字符或代码类型等因素进行分块。许多开源框架都可以协助进行文档注入，其中包括 LlamaIndex 和 LangChain。

嵌入： 嵌入技术使用专门的机器学习模型（向量嵌入模型），将数据转换为数值向量，使您能够运用数学运算来评估数据片段之间的相似性和差异性。借助嵌入技术，您可以将文本（或图像）转换为向量，从而捕获内容的核心含义，同时剔除不相关的细节。嵌入过程可能会为数据块分配数值（例如 [1.2，-0.9，0.3]），并在向量数据库这种更大的系统中为其添加索引。

在向量数据库中，此数值可帮助 RAG 架构指示内容块之间的关联，并对数据进行整理以优化检索。这种索引方式旨在对向量进行结构化处理，从而将相似的概念存储在相邻的坐标中。例如，“咖啡”和“茶”将会置于临近位置，“热饮”也会被置于较近位置。而“手机”和“电视”等不相关概念则会放置到较远位置。两个向量点之间的距离或接近程度，有助于模型判断应检索哪些信息，并将这些信息纳入用户查询的输出结果中。

存储：来自多个来源（您选择的外部文档及大语言模型）的组合数据会被存储在中央存储库中。

**第 2 步：检索**

将数据编入向量数据库后，算法便会搜索并检索与用户提示词和查询相关的信息片段。LangChain 等框架支持许多不同的检索算法，其中包括基于语义、元数据和父文档等数据相似性的检索。

在开放域使用者设置中，信息检索来自互联网上已添加索引的文档，可通过信息源的 API 对这些文档进行访问。在封闭域的企业设置中，信息需要保持私密性且不受外部来源的影响，通过 RAG 架构进行检索，这可以保持本地状态并提高安全性。

最后，将检索到的数据注入提示词中并发送给 LLM 进行处理。

**第 3 步：生成**

输出： 向用户呈现响应内容。如果 RAG 方法按预期发挥作用，用户就会获得基于所提供的源知识的准确回答。


### Tool Calling（工具调用）

大模型训练完就封印了，知识一成不变，根本没法去读取或修改外部数据，这不就等于被锁死了嘛？

这个 Tool Calling 机制可算是把之前的短板给补上了，Tool Calling 能让你注册各种工具，也就是用户自定义的服务，它就能把大语言模型和外部系统的 API 接起来。

这样一来，大模型就能实时获取数据，还能帮你代劳处理各种数据操作，简直省心又高效！

Spring AI 支持工具调用，非常方便，它帮你把工具调用的对话流程全包了，你只需要把工具写成一个带 @Tool 注解的方法，然后在 Prompt 选项里一加，模型就能直接用。

能在一个 Prompt 里定义和调用多个工具，提升效率

![SpringAI的提示词填充流程](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/20260104205716736.jpg)

大概的处理流程如下：

- （1）想让模型用某个工具，就在会话请求里把它的定义给加上，每个工具的定义都包含名字、描述，还有输入参数的结构。
- （2）当模型决定调用某个工具时，它会返回一个响应，里面包含工具名称和按照预定义结构传入的参数。
- （3）应用程序负责使用工具名称来识别并根据所提供的输入参数来执行该工具。
- （4）工具调用的结果会被应用程序处理。
- （5）应用会把工具调用的结果原封不动地传回给模型。
- （6）模型会把工具调用的结果当作额外的上下文，来生成最终的回复。

### Structured Output（结构化输出）

这种结构化输出转换采用了精心设计的提示语，一般需要与模型进行多次交互才能达到所需的格式化效果。

### Embeddings（嵌入）

嵌入（Embeddings）其实就是把文本、图片或者视频转化成一串数字，用来表示它们之间的关系。

嵌入的原理是把文本、图片和视频都变成一串浮点数，这串数叫：向量，这些向量专门用来捕捉内容的含义，而向量的长度，就叫：向量维度。

简单来说，就是通过算两段文本的向量表示之间的数值距离，应用就能判断出生成这些嵌入向量的原始对象有多相似。


## Spring AI 核心 API

### 1、AI Model API（AI 模型 API）
AI Model API 支持在不同 AI 服务商之间无缝切换，兼容 Chat 、 Text to Image 、 Audio Transcription 、 Text to Speech 和 Embedding 等模型，无论是 synchronous 还是 stream 的 API 接口都搞定，想深入调用模型专属功能也完全没问题。

Spring AI 定义了核心的模型抽象：

    Model：所有模型能力的接口；
    ChatModel：聊天模型的接口；
    StreamingModel：支持流式响应的聊天模型接口；
    StreamingChatModel：支持流式响应的聊天模型接口；
    ChatClient：聊天模型客户端接口；

Chat Model API 支持 OpenAI、Microsoft、Amazon、Google、Amazon Bedrock、Hugging Face 等多个 AI 模型，包括国内的 DeepSeek、ZhiPu 等也都支持，简直不要太爽。

### 2、Vector Store API（向量存储 API）

Spring AI 提供了跨多个提供商的便携式向量存储 API，其中包括一种类似于 SQL 的新型元数据过滤 API，该 API 也具有可移植性。

Spring AI 目前支持 10 多种向量数据库，根据需要选择。

### 3、Tool Calling API（工具调用 API）

Spring AI 让 AI 模型调用你的工具服务变得超简单，直接在方法上使用 @Tool 注解，或者是 POJO java.util.Function 对象也能搞定工具服务。

![工具调用](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/20260107151649429.jpg)

## Spring AI 聊天模型 API 

### Chat Model API

Chat Model API，即：聊天模型 API，它提供了将基于人工智能的聊天完成功能集成到其应用程序中的能力，它利用诸如 GPT 这样的预训练语言模型，以自然语言形式生成对用户输入的类似人类的回答。

Chat Model API 负责把一个提示或者一段对话片段发给 AI 模型，然后模型根据它训练过的数据和对自然语言模式的理解，生成一个完整的回复或者对话的延续。

生成的回复会返回给应用，应用可以把它展示给用户，然后拿去进一步处理。

Spring AI Chat Model API 的主要类和接口：

![spring ai chat model api](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/springaichatmodelapi.jpg)

Chat Model API 的设计初衷就是提供一个简单又灵活的接口，方便开发者和各种 AI 模型打交道，换模型的时候几乎不用改代码，符合 Spring 模块化、灵活可替换的设计哲学。

Chat Model API 把和 AI 模型的通信给统一起来了，它自动搞定请求准备和响应解析这些复杂操作，比如，Chat Model API 用 Prompt 来封装输入、 使用 ChatResponse 来处理输出，让开发者直接用一个简洁明了的 API 就能搞定一切。


![chat model api](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/20260107154743189.jpg)

主要包括 ChatModel 和 StreamingChatModel 两大 API，用来和不同厂商的 AI 对话模型打交道，这样就能轻松集成和切换不同的 AI 服务，同时让客户端应用保持一致的 API。

### ChatModel 接口

```java
public interface ChatModel extends Model<Prompt, ChatResponse>, StreamingChatModel {

    default String call(String message) {
       Prompt prompt = new Prompt(new UserMessage(message));
       Generation generation = call(prompt).getResult();
       return (generation != null) ? generation.getOutput().getText() : "";
    }

    default String call(Message... messages) {
       Prompt prompt = new Prompt(Arrays.asList(messages));
       Generation generation = call(prompt).getResult();
       return (generation != null) ? generation.getOutput().getText() : "";
    }

    @Override
    ChatResponse call(Prompt prompt);

    default ChatOptions getDefaultOptions() {
       return ChatOptions.builder().build();
    }

    default Flux<ChatResponse> stream(Prompt prompt) {
       throw new UnsupportedOperationException("streaming is not supported");
    }

}
```

ChatModel 主要提供了 call 和 stream 两个请求方法，带有字符串参数的 call 方法简化了初始使用过程，避免了更复杂且高级的 Prompt 和 ChatResponse 类所带来的复杂性。

每个大模型都会有自己的 ChatModel，比如 OpenAiChatModel、DeepSeekChatModel 等等，它们都是 ChatModel 的实现类，这样各大厂商只需要实现 ChatModel 接口就能实现扩展。

虽然 ChatModel 可以发起 AI 调用，不过在实际项目里，大家更习惯用 call() 方法，它接收一个 Prompt 实例，返回个 ChatResponse ，用起来顺手多了，比如：

chatClient.prompt(message).call().content();

一般都是创建对应模型的 ChatClient 再发起调用，这个后面会详细的使用教程。

### StreamingChatModel 接口

StreamingChatModel 接口的所有源码:

```java
@FunctionalInterface
public interface StreamingChatModel extends StreamingModel<Prompt, ChatResponse> {

	default Flux<String> stream(String message) {
		Prompt prompt = new Prompt(message);
		return stream(prompt).map(response -> Optional.ofNullable(response.getResult())
			.map(Generation::getOutput)
			.map(AssistantMessage::getText)
			.orElse(""));
	}

	default Flux<String> stream(Message... messages) {
		Prompt prompt = new Prompt(Arrays.asList(messages));
		return stream(prompt).map(response -> Optional.ofNullable(response.getResult())
			.map(Generation::getOutput)
			.map(AssistantMessage::getText)
			.orElse(""));
	}

	@Override
	Flux<ChatResponse> stream(Prompt prompt);

}
```

## Spring AI 聊天客户端 API

### Chat Client API

Chat Client API，即：聊天客户端 API，它提供了一个流式 API 接口，用来和 AI 模型进行通信，支持同步和流式编程两种编程模型。

ChatClient 是一个接口，只有一个 DefaultChatClient 实现类。

ChatClient 实例是用 ChatClient.Builder 对象创建的，主要接收一个 ChatModel 对象，你可以直接用自动配置好的 ChatClient.Builder 实例，或者也可以手动创建一个，见后面的教程。

除了构建 ChatClient 实例的方法，平时对话主要用到的就是 ChatClient#prompt 方法，用来给大模型发送消息。

AI 模型主要处理两种消息：

 - 系统消息：默认是系统自动生成的，也可以自己定义，主要用来引导对话走向。
 - 用户消息：就是用户直接输入的提示词内容；

ChatClient 和 ChatModel 其实可以类比成 JDBC，从角色和功能上都挺像的：

 - ChatModel：相当于 JDK 里的核心 JDBC 库，比如：JDBC Driver，不同的厂商可以有多个不同的实现；
 - ChatClient：相当于 JdbcClient ，它是基于 ChatModel 构建的，通过 Advisor 提供更高级的特性，能记住和模型之前的交互，还能把额外的上下文加进提示词里，甚至让模型表现出更智能的代理行为。


![chatmodelchatclient.png](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/chatmodelchatclient.png)

### ChatClient 核心方法

ChatClient#prompt 有 3 个重载方法：

 - prompt()：这个是不带参数的方法，能让你直接上手流畅式 API，轻松构建用户、系统以及其他提示部分。
 - prompt(Prompt prompt)：这个方法接受一个 Prompt 参数，你可以传入用 Prompt 的非流畅式 API 创建好的 Prompt 实例。
 - prompt(String content)：这个方法和前面那个差不多，直接接收用户输入的文本内容，简单方便。

```java
@RestController
public class ChatController {

    private final ChatClient chatClient;

    public ChatController(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    @GetMapping("/chat")
    String generation(String message) {
        return this.chatClient.prompt(message).call().content();
    }
}
```

### ChatClient 回复机制

ChatClient 流式 API 提供了好几种方式，来格式化 AI 模型的返回结果。

返回 ChatResponse 对象

如下面示例代码：
```java
ChatResponse chatResponse = chatClient.prompt()
.user("你是什么模型？")
.call()
.chatResponse();
```

AI 模型返回的结果是个结构丰富的数据，由类型 ChatResponse 定义。

ChatResponse 不仅包含生成响应的元数据，还可能包含多个响应，每个都有自己的元数据，这些元数据里会记录用了多少个 Token，这可太关键了，因为托管的 AI 模型都是按每次请求/响应用的 Token 数来收费的。

### 返回一个实体（Entity）

我们一般希望返回一个基于返回字符串映射的实体类，entity() 方法就提供了这种功能。

比如要获取某个用户的住址列表：
```java
record UserAddress(String username, List<String> addressList) {

}
```

返回结果时就使用 entity 方法进行格式化：

```java
UserAddress userAddress = chatClient.prompt()
.user("获取用户名为 Jack 的住址列表")
.call()
.entity(UserAddress.class);
```

如果实体类带泛型，它还有一个重载 entity(ParameterizedTypeReference<T> type) 方法 ，示例代码如下：
```java
List<UserAddress> userAddressList = chatClient.prompt()
.user("获取最近活跃的前 5 个用户的住址列表")
.call()
.entity(new ParameterizedTypeReference<List<UserAddress>>() {});
```

流式响应
```java
Flux<String> output = chatClient.prompt()
    .user("你是什么模型？")
    .stream()
    .content();
```
这里使用的是 Flux<String>，当然你也可以用 Flux<ChatResponse> chatResponse() 方法来流式处理 ChatResponse 。

### 消息元数据

ChatClient 支持给用户消息和系统消息都加上元数据，这能给 AI 模型或者后续处理提供额外的上下文和信息，用起来特别实用。

### 默认元数据支持

在 ChatClient 构建器级别配置默认的元数据：

```java
@Configuration
public class ChatClientConfig {
    
  	@Bean
    public ChatClient chatClient(ChatClient.Builder builder) {
        return builder
            .defaultSystem(s -> s.text("你是一个得力的翻译助手。")
                .metadata("assistantType", "general")
                .metadata("version", "1.0"))
            .defaultUser(u -> u.text("Default user context")
                .metadata("sessionId", "default-session"))
            .build();
    }
}
```
### 给用户消息添加元数据

你可以通过 metadata() 方法给用户消息添加元数据：

```java
String response = chatClient.prompt()
    .user(u -> u.text("你是什么模型?")
        .metadata("messageId", "msg-101")
        .metadata("userId", "100001")
        .metadata("priority", "high"))
    .call()
    .content();

```

也可以通过 Map<String, Object> 来一次性传入，这个 metadata 还有重载方法。

### 给系统消息添加元数据

可以给系统消息加上元数据：

```java
String response = chatClient.prompt()
.system(s -> s.text("你是一个得力翻译助手。")
.metadata("version", "1.0")
.metadata("model", "gpt-4.1-mini"))
.user("翻译单词 Guice")
.call()
.content();
```

这里指定了具体的模型及版本号。

### 元数据验证

ChatClient 会校验元数据，确保数据完整性和可靠性：

 - 元数据的键（key）不能为 null 或空字符串；
 - 元数据的值（value）不能为 null 哦！
 - 传 Map 的时候，key 和 value 都不能为 null。

### 访问元数据
元数据会自动包含在生成的 UserMessage 和 SystemMessage 对象里，你可以通过消息的 getMetadata() 方法轻松调用，这在处理顾问消息或者查看对话历史时特别实用。

### 使用默认值

为了避免在运行时代码里反复写系统提示词，可以在 @Configuration 类里创建一个 ChatClient 实例，这样使用 ChatClient 就不用重复写系统提示词了。

### 默认系统文本

示例
```java
@Configuration
public class ChatClientConfig {

    @Bean
    public ChatClient chatClient(ChatClient.Builder builder) {
        return builder.defaultSystem("你是一个得力的翻译助手，XXX。")
                .build();
    }

}
```
带参数的默认系统文本

```java
@Configuration
public class ChatClientConfig {

    @Bean
    public ChatClient chatClient(ChatClient.Builder builder) {
        return builder.defaultSystem("你是一个友好的聊天机器人，以 {voice} 的口吻回答问题。")
                .build();
    }

}
```

```java
@RestController
public class ChatController {
  
	private final ChatClient chatClient;

	public ChatController(ChatClient chatClient) {
		this.chatClient = chatClient;
	}

	@GetMapping("/chat")
	public String completion(@RequestParam(value = "message") String message, 
                                 String voice) {
		return this.chatClient.prompt()
						.system(sp -> sp.param("voice", voice))
						.user(message)
						.call()
						.content();
	}

}
```
在上面的例子中，用了一个占位符来指定系统文本中的回复语气，这样就能在运行时而不是设计时确定要回复的语气。

### 聊天记忆

ChatMemory个接口用于存储聊天对话的历史记录，它提供了向对话中添加消息、从对话中检索消息以及清除对话历史记录的方法。

ChatMemory 目前内置了一个实现： MessageWindowChatMemory ：

MessageWindowChatMemory 会把消息窗口控制在指定的最大数量内（默认 20 条），要是超限制了，旧消息就会被踢出去，但系统消息会留着不删，如果要来个新的系统消息，之前所有系统消息都会被清空。

通过这样的机制，既能保证对话上下文永远是最新的，又不会把内存给撑爆。

MessageWindowChatMemory 由 ChatMemoryRepository 抽象类提供支持，该抽象类为聊天会话记忆提供了存储实现。

目前有多种实现方式可供选择：

 - InMemoryChatMemoryRepository（内存）
 - JdbcChatMemoryRepository（JDBC）
 - CassandraChatMemoryRepository（Cassandra 分布式数据库）
 - Neo4jChatMemoryRepository（Neo4j 图数据库）

根据需求使用相应的存储方式即可。


