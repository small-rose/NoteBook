---
layout: default
title: Spring AI Demo
parent: Spring AI
has_children: true
nav_order: 700
---


Here are commonly used Spring AI examples .
{: .fs-6 .fw-300 }


## Table of contents
{: .no_toc .text-delta }


## spirng ai 接入openai入门案例


### 父子工程结构 POM.XML

父工程 `pom.xml` :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>4.2.0</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>
	<groupId>com.small.rose</groupId>
	<artifactId>boot4-ai</artifactId>
	<version>0.0.1</version>
	<packaging>pom</packaging>
	<name>boot4-ai-best-practice</name>
	<description>Spring AI 最佳实践</description>

	<modules>
		<module>boot4-ai-chat-deepseek</module>
		<module>boot4-ai-chat-openai</module>
		<module>boot4-ai-chat-ollama</module>
		<module>boot4-ai-chat-zhipu</module>
		<module>boot4-ai-chat-zhipu2</module>
		<module>boot4-ai-chat-mutil</module>
	</modules>

	<properties>
		<java.version>21</java.version>
		<spring-ai.version>2.0.3</spring-ai.version>
		<springdoc.version>3.2.1</springdoc.version>
	</properties>


	<dependencyManagement>
		<dependencies>
 
			<dependency>
				<groupId>org.springframework.ai</groupId>
				<artifactId>spring-ai-bom</artifactId>
				<version>${spring-ai.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
			<!-- springdoc-openapi（Swagger UI + OpenAPI 文档）
			     原因：spring-boot-dependencies 不管理 springdoc 版本，必须在父POM统一指定，
			     这样子模块引入时不用写 version，将来升级只改 springdoc.version 一处 -->
			<dependency>
				<groupId>org.springdoc</groupId>
				<artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
				<version>${springdoc.version}</version>
			</dependency>
		</dependencies>
	</dependencyManagement>

	<build>
		<!-- 原因：聚合POM(packaging=pom)若把插件直接写在 <build><plugins> 里，
		     子模块是靠“继承副作用”被动拿到配置的；规范写法是父POM用 pluginManagement
		     提供默认配置，子模块在自己的 <plugins> 里声明 <plugin> 引用。
		     插件配置（jvmArguments/workingDirectory/excludes）仍会随继承传递给子模块，行为不变 -->
		<pluginManagement>
			<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
				<configuration>
					<!-- 仅放开未命名模块（即第三方JAR 如Netty）的本地调用权限，
                         如果不设置，Java 25未来版本会直接阻止该调用，导致Netty无法加载本地库，应用启动失败。
                         此处参数仅对 mvn spring-boot:run 生效；
                         IDEA启动应用，在 VM options 中添加此参数；
                         在生产Docker环境，也需要单独进行设置 -->
					<jvmArguments>--enable-native-access=ALL-UNNAMED</jvmArguments>
					<!-- 统一 mvn spring-boot:run 的工作目录为多模块根目录 -->
					<workingDirectory>${maven.multiModuleProjectDirectory}</workingDirectory>
					<excludes>
						<exclude>
							<groupId>org.projectlombok</groupId>
							<artifactId>lombok</artifactId>
						</exclude>
					</excludes>
				</configuration>
			</plugin>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<!-- 原因：Lombok 是【编译期注解处理器】，必须通过 annotationProcessorPaths 显式告诉
				     javac 去执行它；否则 @Data/@Slf4j 不会生成 getter/setter/日志字段，
				     并且 javac 会提示“注解处理器被 classpath 隐式加载”之类的告警。
				     这里覆盖 default-compile/default-testCompile 两个默认执行，是为了让
				     主代码和测试代码都能用上 Lombok（版本由 spring-boot-dependencies 的
				     lombok.version 统一管理，此处不必写 version） -->
				<executions>
					<execution>
						<id>default-compile</id>
						<phase>compile</phase>
						<goals>
							<goal>compile</goal>
						</goals>
						<configuration>
							<annotationProcessorPaths>
								<path>
									<groupId>org.projectlombok</groupId>
									<artifactId>lombok</artifactId>
								</path>
							</annotationProcessorPaths>
						</configuration>
					</execution>
					<execution>
						<id>default-testCompile</id>
						<phase>test-compile</phase>
						<goals>
							<goal>testCompile</goal>
						</goals>
						<configuration>
							<annotationProcessorPaths>
								<path>
									<groupId>org.projectlombok</groupId>
									<artifactId>lombok</artifactId>
								</path>
							</annotationProcessorPaths>
						</configuration>
					</execution>
				</executions>
			</plugin>
			</plugins>
		</pluginManagement>
	</build>
</project>

```

子工程 `pom.xml` :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.small.rose</groupId>
        <artifactId>boot4-ai</artifactId>
        <version>0.0.1</version>
    </parent>
    <artifactId>boot4-ai-chat-openai</artifactId>
     <name>boot4-ai-chat-openai</name>
    <description>spring-ai-chat-openai</description>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc</artifactId>
        </dependency>
        <!-- 原因：引入后自动获得 Swagger UI 与 OpenAPI 文档，
             无需任何代码：启动后访问
               Swagger UI  http://localhost:8080/swagger-ui.html
               OpenAPI JSON http://localhost:8080/v3/api-docs
             版本由父POM dependencyManagement 统一管理（springdoc 3.x 才支持 Spring Boot 4，
             2.x 只支持 Boot 3.x，用错会导致启动失败），故这里不写 version -->
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
        </dependency>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>  <!-- 原因：optional=true 防止 lombok 被下游模块当传递依赖继承 -->
        </dependency>
        <!-- OpenAi -->
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-starter-model-openai</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

### 配置文件

`resources\application.yaml`

```yaml
spring:
  application:
    name: boot4-ai-chat
  ai:
    openai:
      api-key: ${OPENROUTER_API_KEY}
      base-url: https://openrouter.ai/api/v1
      chat:
        model: ${OPENROUTER_CHAT_MODEL:xiaomi/mimo-v2.5}
        max-completion-tokens: 8192
```


`.env` 文件可以放敏感信息：

```text
OPENROUTER_API_KEY=sk-xxxx
OPENROUTER_CHAT_MODEL=xiaomi/mimo-v2.5
```


`resources\META-INF\spring.factories`

```text
org.springframework.boot.EnvironmentPostProcessor=\
  com.small.rose.boot4aichat.config.EnvEnvironmentPostProcessor
```

### 环境变量读取


`EnvEnvironmentPostProcessor`:

```java
package com.small.rose.boot4aichat.config;


import org.jspecify.annotations.NonNull;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.EnvironmentPostProcessor;
import org.springframework.boot.SpringApplication;
import org.springframework.core.env.ConfigurableEnvironment;
import org.springframework.core.env.MapPropertySource;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.HashMap;
import java.util.Map;


/**
 * @Project: boot4-ai
 * @Author: 张小菜
 * @Description: [ DotenvEnvironmentPostProcessor ] 说明： 无
 * @Function: 功能描述： 无
 * @Date: 2026/11/26 周四 15:33
 * @Version: v1.0
 *
 * * 加载本地的 .env 文件（不提交git），防止API-KEY泄漏
 * * 生产Docker镜像中不能有 .env 同名文件，要使用命令行参数或者系统环境变量（SpringBoot原生支持），或者使用 prod.env 文件加载系统环境变量
 * * 生产Docker镜像中如果有 .env 同名文件，.env 中的值会覆盖Docker系统环境变量（addFirst优先级更高）
 * * */
public class EnvEnvironmentPostProcessor implements EnvironmentPostProcessor {

    private static final Logger log = LoggerFactory.getLogger(EnvEnvironmentPostProcessor.class);

    @Override
    public void postProcessEnvironment(@NonNull ConfigurableEnvironment environment, @NonNull SpringApplication application) {
        // 多模块工程：优先读取当前工作目录下的 .env，找不到时回退到父目录（仓库根目录）查找
        Path dotenvPath = Path.of(".env");
        if (!Files.exists(dotenvPath)) {
            dotenvPath = Path.of("..", ".env");
        }
        if (!Files.exists(dotenvPath)) {
            log.debug(".env file not found, skipping");
            return;
        }

        try {
            Map<String, Object> properties = new HashMap<>();
            Files.readAllLines(dotenvPath).stream()
                    .map(String::trim)
                    .filter(line -> !line.isEmpty() && !line.startsWith("#"))
                    .forEach(line -> {
                        int idx = line.indexOf('=');
                        if (idx > 0) {
                            String key = line.substring(0, idx).trim();
                            String value = line.substring(idx + 1).trim();
                            if (value.length() >= 2
                                    && ((value.startsWith("\"") && value.endsWith("\""))
                                    || (value.startsWith("'") && value.endsWith("'")))) {
                                value = value.substring(1, value.length() - 1);
                            }
                            properties.put(key, value);
                        }
                    });

            if (!properties.isEmpty()) {
                environment.getPropertySources().addFirst(new MapPropertySource("dotenv", properties));
                log.info("Loaded {} properties from .env file", properties.size());
            }
        } catch (IOException e) {
            log.warn("Failed to read .env file: {}", e.getMessage());
        }
    }
}
```

###  聊天客户端配置

`ChatClientConfig` :

```java
package com.small.rose.boot4aichat.config;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.model.ApiKey;
import org.springframework.ai.openai.OpenAiChatModel;
import org.springframework.ai.openai.OpenAiChatOptions;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/**
 * @Project: boot4-ai
 * @Author: 张小菜
 * @Description: [ ChatClientConfig ] 说明： 无
 * @Function: 功能描述：    聊天模型配置文件，支持配置多个
 * @Date: 2026/11/26 周四 15:37
 * @Version: v1.0
 */
@Configuration
public class ChatClientConfig {

    @Bean
    public ChatClient openAiChatClient(){
        ApiKey customApiKey = () -> {
            // 从任意地方获取 API Key
            return "XXX";
        };

        // 构建 ChatModel 实例
        OpenAiChatModel chatModel = OpenAiChatModel.builder()
                .options(OpenAiChatOptions.builder()
                        .apiKey(customApiKey.getValue())
                        .build())
                .build();

        // 构建 ChatClient 实例
        ChatClient openAiChatClient = ChatClient.builder(chatModel).build();
        return openAiChatClient ;
    }
}
```

###  controller 演示文件

`OpenAiChatController`

```java
package com.small.rose.boot4aichat.web.controller;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.annotation.Resource;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;
import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.model.Generation;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.openai.OpenAiChatModel;
import org.springframework.http.MediaType;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;

/**
 * @Project: boot4-ai
 * @Author: 张小菜
 * @Description: [ OpenAiChatController ] 说明： 无
 * @Function: 功能描述：  OpenAI 聊天Controller（通过OpenRouter网关访问OpenAI模型）
 * @Date: 2026/11/26 周四 20:22
 * @Version: v1.0
 */
@Tag(name = "OpenAI 聊天接口", description = "OpenAI 聊天接口")
@Slf4j
@RestController
@RequestMapping("/openai")
public class OpenAiChatController {

    /**
     * 使用 OpenAI ChatModel
     */
    @Resource
    private OpenAiChatModel openAiChatModel;

    @Resource(name = "openAiChatClient")
    private ChatClient openAiChatClient;

    /**
     * 聊天接口（ChatModel)）
     * @param message
     * @return
     */
    @Operation(summary = "openAiChatModel 简单聊天, call 同步调用，响应String")
    @GetMapping("/chat")
    public String chat(@RequestParam(value = "message") String message) {
        return openAiChatModel.call(message);
    }

    /**
     * 聊天接口（openAiChatModel）
     * @param message
     * @return
     */

    @Operation(summary = "openAiChatModel 简单聊天, call 包装提示词，响应 ChatResponse")
    @GetMapping("/chat2")
    public String chat2(@RequestParam(value = "message") String message) {
        //openAiChatModel.
        ChatResponse chatResponse = openAiChatModel.call(new Prompt(message));
        List<Generation> results = chatResponse.getResults();
        String result = results.stream()
                .filter(r -> r.getOutput() != null)
                .map(r -> r.getOutput().getText())
                .filter(StringUtils::hasLength).collect(Collectors.joining(""));
        return result;
    }


    @Operation(summary = "client简单聊天")
    @GetMapping("/clientChat")
    public String clientChat(@Parameter(description = "输入问题") @RequestParam(value = "message") String message,
            @Parameter(description = "口吻") @RequestParam(value = "voice", required = false, defaultValue = "聊天AI助手") String voice) {
        log.info("调用openAi clientChat，输入问题：{}。口吻：{}", message, voice);
        return openAiChatClient.prompt(message)
                .system(sp -> sp.param("voice", voice))
                .call()
                .content();
    }

    @Operation(summary = "client流式聊天")
    @GetMapping(value = "/clientStreamText", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<Map<String, String>> clientStreamText(@Parameter(description = "输入问题") @RequestParam(value = "message") String message,
            @Parameter(description = "口吻") @RequestParam(value = "voice", required = false, defaultValue = "聊天AI助手") String voice) {
        log.info("调用openAi clientStreamText，输入问题：{}。口吻：{}", message, voice);
        return openAiChatClient.prompt()
                .system(sp -> sp.param("voice", voice))
                .user(u -> u.text(message)
                        .metadata("userId", "100001"))
                .stream()
                .chatResponse()
                .mapNotNull(r -> {
                    if (r.getResult() == null) {
                        return null;
                    }
                    return r.getResult().getOutput().getText();
                })
                .filter(StringUtils::hasLength)
                .map(text -> Collections.singletonMap("context", text));
    }
}
```

