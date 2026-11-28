---
layout: default
title: Spring AI Prompts
parent: Spring AI
has_children: true
nav_order: 700
---


Here are commonly used Spring AI examples .
{: .fs-6 .fw-300 }


## Table of contents
{: .no_toc .text-delta }



## 常见聊天模型

- 国内
  - 
    - [deepseek](https://platform.deepseek.com/) 国产高性价比代表，推理与代码能力强，适合大规模调用
    - [智谱 GLM](https://open.bigmodel.cn/) 清华系背景，中文能力稳定，政企和 ToB 场景常用。
    - [MiniMax](https://platform.minimaxi.com/) 偏应用型模型，适合对话生成、虚拟角色、内容生产。
    - [Kimi](https://platform.moonshot.cn/) 超长上下文是核心优势，适合知识库、长文档问答。
    - [通义千问](https://bailian.console.aliyun.com/) 阿里云出品，模型覆盖面广，云生态整合度高。
    - [豆包](https://www.doubao.com/) 字节跳动出品，偏应用侧，内容生成与产品化能力强。
    - [硅基流动](https://siliconflow.cn/) 国产模型聚合与推理加速平台，性价比高，工程友好。

- 国外
  - 
    - [OpenAI](https://platform.openai.com/) 行业标杆平台，模型生态最成熟，支持 GPT-4o、多模态、函数调用，整体效果稳定。
    - [Anthropic Claude](https://platform.claude.com/) 长文本理解和写作能力突出，代码与文档分析场景表现优秀。
    - [Google Gemini](https://aistudio.google.com/) Google 旗舰模型，原生多模态，图像、视频、复杂推理能力强。
    - [Mistral AI](https://console.mistral.ai/) 	欧洲模型代表，开源友好，推理与代码能力强。
    - [OpenRouter](https://openrouter.ai/) 	海外模型聚合平台，一个 Key 调用多家主流模型，适合多模型对比与切换。


## Spring AI 支持哪些模型

OpenAI、Claude、Gemini、DeepSeek、Ollama、国产模型也一大堆，看起来都能用，但一落到工程层面，问题就来了：支不支持文生图？函数调用呢？能不能流式返回？失败了能不能自动重试？线上出了问题有没有监控手段？

这些能力，决定的不是模型聪不聪明，而是系统能不能稳定跑、敢不敢上生产。

Spring AI 本质上是一个「模型抽象层」，它的价值在于屏蔽厂商差异，让你用统一的方式接入不同模型。但前提是：模型本身要具备足够完整的工程能力，否则再好的抽象也兜不住坑。

spring AI 支持的模型有枚举类可查：

```java
public final class SpringAIModels {

	private SpringAIModels() {
		// Avoids instantiation
	}

	public static final String ANTHROPIC = "anthropic";

	public static final String AZURE_OPENAI = "azure-openai";

	public static final String BEDROCK_COHERE = "bedrock-cohere";

	public static final String BEDROCK_CONVERSE = "bedrock-converse";

	public static final String BEDROCK_TITAN = "bedrock-titan";

	public static final String MISTRAL = "mistral";

	public static final String OCI_GENAI = "oci-genai";

	public static final String OLLAMA = "ollama";

	public static final String OPENAI = "openai";

	public static final String OPENAI_SDK = "openai-sdk";

	public static final String POSTGRESML = "postgresml";

	public static final String STABILITY_AI = "stabilityai";

	public static final String TRANSFORMERS = "transformers";

	public static final String VERTEX_AI = "vertexai";

	public static final String GOOGLE_GEN_AI = "google-genai";

	public static final String DEEPSEEK = "deepseek";

	public static final String ELEVEN_LABS = "elevenlabs";

}
```
这张表格对比了 Spring AI 支持的模型：

|大模型厂商	|多模态	|工具/函数调用 |流式响应 |重试 |可观察 |内置JSON |本地部署 |OpenAI API 兼容性|
|-------|----|-------|----|-------|----|-------|----|-------|
|Anthropic Claude|text, pdf, image	|✅	|✅	|✅	|✅	|❌	|❌	|❌|
|DeepSeek（OpenAI-proxy）|text |✅ |✅ |✅ |✅ |✅ |✅ |✅|
|Google GenAI |text, pdf, image, audio, video|✅ |✅ |✅ |✅ |✅ |❌ |❌|
|Groq（OpenAI-proxy） |text, image |✅ |✅ |✅ |✅ |❌ |❌ |✅|
|Mistral AI	|text, image, audio|✅|✅|✅ |✅ |✅ |❌ |✅|
|MiniMax (Anthropic-proxy)|text, image |✅ |✅ |✅ |✅ |❌ |❌ |✅|
|NVIDIA（OpenAI-proxy）|text, image| ✅ |✅ |✅ |✅ |❌ |❌ |✅|
|Ollama	|text, image |✅ |✅ |✅ |✅ |✅ |✅ |✅|
|OpenAI	|In：text, image, audio Out：text, audio|✅ |✅ |✅ |✅ |✅ |❌ |✅|
|Perplexity（OpenAI-proxy）|text	|❌	|✅	|✅	|✅	|❌	|❌|✅|
|Amazon Bedrock Converse|text, image, video, docs（pdf, html, md, docx 等） |✅ |✅ |✅ |✅ |❌ |❌ |❌

Spring AI 2.0 新变化：

> Spring AI 2.0 移除了对 Azure OpenAI、Google VertexAI Gemini、HuggingFace、Moonshot AI、OCI GenAI / Cohere、OpenAI SDK（Official）、QianFan、ZhiPu AI 等厂商大模型的官方维护，MiniMax 也改成了与 Anthropic 兼容的方式。
>
>不是 Spring AI 支持不了，而是 Spring AI 正在收缩官方维护范围，把部分厂商集成从主仓库迁移到社区维护模式，参考文章：天塌了！Spring AI 2.0 宣布移除智谱！！
>
>所以，本质上是可以通过 OpenAI-proxy / Anthropic-proxy 的方式接入，或者通过厂商自己维护的社区开源项目，但不再提供官方适配和维护了。

详细列出了它们所能支持的各项能力：

|能力 |说明|
|----|----|
|多模态 |模型能处理的输入类型，比如文本、图片、音频、视频|
|工具 / 函数调用 |模型是否支持函数调用或使用工具|
|流式响应 |模型是否支持流式输出，边生成边返回结果|
|重试 |是否支持重试机制，一般用于请求失败自动补偿|
|可观测性 |是否提供监控和调试能力，方便定位和排查问题|
|内置 JSON |是否原生支持 JSON 输出格式，可直接结构化使用|
|本地部署 |模型是否可以在本地运行，一般意味着更高的隐私性和可控性|
|OpenAI API 兼容性|是否兼容 OpenAI 的 API 调用方式，可无缝替换接入|

看完以上两张表，你基本就能判断哪个模型适合 Demo，哪个能进生产，哪个适合私有化部署。
如何选型？

从上面这份对比表可以看出来，并不存在全能型大模型，只有更适合当前场景的选择：

- 如果追求生态成熟、文档齐全、踩坑最少，OpenAI 系列依然是最稳妥的方案；
- 如果更在意成本、私有化、本地运行能力，像 Ollama、DeepSeek 这类方案反而更灵活；
- 如果在云厂商体系内，Azure OpenAI、VertexAI Gemini、Amazon Bedrock，更适合强绑定云平台的企业级项目。

在 Spring AI 的语境下，真正拉开差距的，并不是模型答得有多好，而是这些工程能力，这些能力决定的是系统的稳定性、可维护性、可扩展性。

所以选型时，不妨先问自己几个问题：

- 模型到底要具备怎样的能力？
- 是不是国产模型就能搞定需求？

答案不同，选择自然不同。

Spring AI 给了你足够的支撑，而上面那张对比表，就是你做出理性选择的底层依据。

建议根据实际需求进行测试，这样才能得出想要的最佳模型。