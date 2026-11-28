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


## 什么是 Prompts

Prompts 就是引导 AI 模型生成特定输出结果的提示词内容。

提示词的设计和措辞，会直接影响模型的回应效果，可以说提示词用得好，效果翻倍，否则可能事半功倍。

提示词的结构在 AI 领域里可是越来越复杂了，一开始，提示词就是简单的字符串，啥也不带。

后来慢慢发展，开始加一些占位符，再往后，OpenAI 更进一步，把多个消息字符串按不同角色分类，比如用户、助手、系统等等，再交给模型处理，这让提示词的结构就更清晰、更强大


##  Prompts 提示词

在 Spring AI 中，Prompts 是和 AI 模型最底层的交互方式，处理 Prompts 提示词和处理 Spring MVC 里的 “View” 视图层很像，你得写一大段字符串，里面留好占位符，用来动态插入内容；也像写 SQL 语句一样，用问号或参数占位符来防注入一样，既灵活又安全。

Spring AI 中提示词就是 Prompt 类，它就像是一个容器，专门用来装一系列有序的 Message 对象和一个可选的模型请求参数 ChatOptions 。

如 Prompt 类的部分源码所示：

```java
public class Prompt implements ModelRequest<List<Message>> {

	private final List<Message> messages;

	private final @Nullable ChatOptions chatOptions;
    
}

```
其中，每个 Message 在提示词里都扮演着独特的角色，内容和功能各不相同，可以涵盖各种场景，比如从用户提问，到 AI 生成的回复，再到相关的背景信息。

这种结构让和 AI 模型的交互变得特别精细和复杂，因为提示词是由多个消息组成的，每个消息都有自己的角色，共同推动对话的进行。



Prompt 对象传递，以 ChatModel 类的源码为例：

```java
public interface ChatModel extends Model<Prompt, ChatResponse>, StreamingChatModel {

	default @Nullable String call(String message) {
		Prompt prompt = new Prompt(new UserMessage(message));
		Generation generation = call(prompt).getResult();
		return (generation != null) ? generation.getOutput().getText() : "";
	}

	default @Nullable String call(Message... messages) {
		Prompt prompt = new Prompt(Arrays.asList(messages));
		Generation generation = call(prompt).getResult();
		return (generation != null) ? generation.getOutput().getText() : "";
	}

	@Override
	ChatResponse call(Prompt prompt);

	/**
	 * Gets the chat options for this model.
	 * @return the chat options
	 * @since 2.0.0
	 */
	default ChatOptions getOptions() {
		return ChatOptions.builder().build();
	}

	/**
	 * @deprecated use {@link #getOptions()} instead.
	 */
	@Deprecated(forRemoval = true)
	default ChatOptions getDefaultOptions() {
		return getOptions();
	}

	default Flux<ChatResponse> stream(Prompt prompt) {
		throw new UnsupportedOperationException("streaming is not supported");
	}

}

```
它提供几个 call 方法，分别接收没的参数类型，但最核心的方法是 ChatModel 的 call() 方法，它接收一个 Prompt 实例，然后返回一个 ChatResponse ，其他方法都是对它的包装。


##  Message 消息

Prompt 类的源码中可以看到，Prompt 构造方法的参数不仅有 String 类型，还有一个 Message 类型，其中 String 类型最终也会包装成 Message 类型再发起调用，Message 才是消息的核心接口。

这个 Message 接口就负责根据不同的消息类型，把 Prompt 的文本内容、一堆元数据属性，还有叫作 MessageType 的分类，全都给封装起来了。

Message 接口的源码如下：

```java
public interface Content {

	String getContent();

	Map<String, Object> getMetadata();
}

public interface Message extends Content {

	/**
	 * Get the message type.
	 * @return the message type
	 */
	MessageType getMessageType();

}
```

实际上：最顶层的是 Content 接口，message在中间， message下面还有一个 AbstractMessage 抽象类。

AbstractMessage 的实现类有四个，不同的实现对应着 AI 模型能处理的各类消息，Message 接口的模型会根据对话中的角色来区分这些消息类别。

AbstractMessage的4个实现类如下：
- ToolResponseMessage
- UserMessage
- AssistantMessage
- SystemMessage

## Roles 角色

Spring AI Message API 如图所示：

![spring ai messages api](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/springaimessagesapi.jpg)

在 Spring AI 里，Role 本质上就是消息角色，用于告诉大模型这条消息是谁说的。

因为大模型的 Chat API 并不是纯文本，而是「Roles + Content」的结构，Spring AI 对这个做了统一抽象。

MessageType 主要有4种角色：

1、系统角色（SYSTEM）

系统角色决定 AI 的行为方式和回应风格，设定它怎么理解输入、怎么回复。这就好比在跟 AI 开聊之前，先给它打个招呼、交代清楚规则。

2、用户角色（USER）

用户角色代表用户输入的内容，比如他们向 AI 提出的问题、下达的指令，或者发表的陈述。这个角色特别关键，因为它是 AI 回应的基础，相当于整个对话的起点。

3、助手角色（ASSISTANT）

助手角色也就是 AI 对用户输入的回应，这可不只是简单地给个答案或反应，它对维持对话的流畅性至关重要。系统会通过记录 AI 之前的回复（助手角色的消息），来确保整个交流逻辑清晰、上下文连贯。

另外，助手消息里还可能包含调用工具角色的请求信息，需要的时候就会拿出来用，比如做计算、拉取数据等等。

4、工具角色（TOOL）

工具角色专门负责在收到助手角色的工具调用请求后，返回额外的信息。

在 Spring AI 中，这些角色都是通过 MessageType 类映射的：

```java
public enum MessageType {

    USER("user"),

    ASSISTANT("assistant"),

    SYSTEM("system"),
    
    TOOL("tool");
}
```

## ChatOptions（聊天参数）

ChatOptions 即聊天参数，代表可以传递给 AI 模型的配置项，其中， ChatOptions 是聊天参数主要的接口，它是 ModelOptions 的子接口。

ChatOptions 接口的关键源码如下：

```java
public interface ChatOptions extends ModelOptions {

	String getModel();
	Float getFrequencyPenalty();
	Integer getMaxTokens();
	Float getPresencePenalty();
	List<String> getStopSequences();
	Float getTemperature();
	Integer getTopK();
	Float getTopP();

}
```
ChatOptions 的类结构图如下：

![ChatOptions 类结构图](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/ChatOptions-class.png)

ChatOptions 只是公共接口，不同的模型还会有不同的实现，比如：OpenAiChatOptions、DeepSeekChatOptions 等等，因为每个大模型厂商的参数各不相同。

所以，我们可以配置应用启动时的全局默认的模型参数，还能根据每次请求单独设置模型参数，想换哪个 AI 模型都行，参数想怎么调就怎么调，这样就更灵活。


![运行流程](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/20260109144340537.jpg)

大概的实现原理如下：

1、启动配置

应用在启动时，ChatModel/StreamingChatModel 会使用配置文件中的默认模型参数进行初始化，以提供默认的配置。

2、运行时配置

每一次 AI 请求时，可以在 Prompt 里可以带上自定义的运行时聊天参数，这些选项可以覆盖启动时的默认设置，并按请求单独生效，不影响全局参数。

3、参数合并流程

合并参数这一步，它会把启动和运行时的配置合在一起，要是运行时有传参，那它直接覆盖启动时的配置，优先使用运行参数。

4、输入处理

转换输入这步会把你的指令一键转成模型原生、专属的格式，完全不用你操心适配问题。

5、输出处理

转换输出这步会把模型的回复，统一打包成标准化的 ChatResponse 格式。

> 把启动时的默认模型参数和运行时参数分开，既能全局配置，又能针对每次请求灵活调整。

## PromptTemplate（提示词模板）

在 Spring AI 中，PromptTemplate 是实现提示模板的核心组件，专门用来搭建结构化的提示语，然后直接丢给 AI 模型去处理，简洁又高效！

Spring AI 默认的提示词模板中的变量是用 `{}` 的语法来标识，也可以自定成分隔符，如 `<>`。

PromptTemplate 类的部分源码：

```java
public class PromptTemplate implements PromptTemplateActions, PromptTemplateMessageActions {

    private static final Log log = LogFactory.getLog(PromptTemplate.class);

	private static final TemplateRenderer DEFAULT_TEMPLATE_RENDERER = StTemplateRenderer.builder().build();
    
    private final String template;

	private final Map<String, Object> variables = new HashMap<>();

	private final TemplateRenderer renderer;
    
}
```

ChatClient 内部是靠 PromptTemplate 这个类来处理用户和系统文本的，运行时会根据传入的值把变量替换成实际内容，这得依赖一个 TemplateRenderer 的实现。

默认情况下，Spring AI 用的是 StTemplateRenderer 这个实现，它基于 Terence Parr 开发的开源 StringTemplate 引擎，挺靠谱的。

要是你想用别的 TemplateRenderer 引擎，直接实现 TemplateRenderer 接口即可。

PromptTemplate 的类结构图：

![PromptTemplate-类结构图](https://docs.zhangxiaocai.cn/Assets/images/spring-ai/PromptTemplate-class.png)

PromptTemplate 类实现了 3 个接口：

- PromptTemplateStringActions：主要用来生成和渲染提示字符串，这是最基础的提示生成方式。
- PromptTemplateMessageActions：专为通过生成和操作 Message 对象来打造提示而设计。
- PromptTemplateActions：它的设计目标是返回 Prompt 对象，这个对象可以传给 ChatModel 来生成响应。

PromptTemplate 有 2 个实现类：

- AssistantPromptTemplate：主要用于构造 Assistant 角色的提示内容。
- SystemPromptTemplate：主要用于定义系统级规则和全局约束，也就是我们常说的系统提示词。
