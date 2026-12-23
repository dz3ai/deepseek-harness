# 本地模型服务与网关

[English](README.md) | 中文

本指南说明如何把本 fork 发布的 Linux x64 桌面 AppImage 连接到本地模型服务或网关，也适用于无法访问 DeepSeek 或公网模型提供方的隔离内网。配置针对 `~/.dsh/profiles/desktop` 这个 Desktop profile；同样的 provider 设置适用于任意 DSH profile。完整的 provider、模型、凭据和兼容性字段说明见上游[模型配置指南](../docs/user/guide/providers.zh.md)。

## 准备服务信息

开始前向服务管理员确认以下信息：

| 项目 | 示例 | 用途 |
| --- | --- | --- |
| Base URL | `http://gateway.internal.example:8000/v1` | 接口根地址；正确路径取决于协议（见下文）。 |
| API 协议 | OpenAI Chat Completions | DSH 自定义模型 API 支持的四种协议之一。 |
| 模型 ID | `my-model` | 网关在请求中要求的精确 id，不是显示名称。 |
| 凭据 | 无，或网关 token | 网关校验 Authorization 或 API key 请求头时需要。 |
| 容量 | 上下文窗口 131072，最大输出 8192 | 服务端真实限制；影响上下文管理和输出上限。 |

接口必须支持流式请求，以及 DSH 在 agent 会话中发送的工具定义；模型在读取文件或执行命令等动作上需要支持工具调用。一个网关若提供多种协议，每种协议需要一个 provider。

## API 协议与地址

每个 provider 只使用一种协议。按网关实际提供的协议选择表单中的 **API 协议**，并按下表填写 **API 地址**：

| 协议 | 存储值 | API 地址 |
| --- | --- | --- |
| OpenAI Chat Completions | `openai-completions` | `http://gateway.internal.example:8000/v1` |
| OpenAI Responses | `openai-responses` | `http://gateway.internal.example:8000/v1` |
| Anthropic Messages | `anthropic-messages` | `http://gateway.internal.example:8000`（客户端会追加 `/v1/messages`） |
| Gemini API | `google-generative-ai` | `http://gateway.internal.example:8000/v1beta`（地址包含 API 版本） |

## 在界面中配置

1. 首次启动时若应用要求填写 DeepSeek API 密钥，选择 **稍后配置**。本地模型 provider 不需要 DeepSeek 账号，也不需要互联网连接。
2. 打开 **设置 → 模型**，选择 **添加模型提供商**。
3. 选择 **自定义模型 API**。
4. 填写表单：
   - **Provider ID**：小写标识，例如 `local-gateway`。它创建后不可修改，并作为凭据名称的基础。
   - **显示名称**：例如 `Local gateway`。
   - **API 地址**和 **API 协议**：按网关选择，见上文「API 协议与地址」。
   - **API 密钥**：填写网关要求的密钥；服务端不校验任何值时填占位值，例如 `none`。兼容 OpenAI 的请求必须带鉴权头，Gemini API 路由也必须提供密钥；缺省时请求在到达服务端之前就会失败。
   - **模型**：选择 **添加模型**，填写 **模型 ID**、**上下文窗口**、**最大输出 token 数**、**输入类型**，以及模型支持时的 **推理等级**。请填写真实容量；provider 默认的 1,000,000 上下文和 128,000 输出对大多数本地模型都偏大。
   - 可以选择 **获取可用模型** 查询网关的模型列表；不支持列表接口的网关，手动填写模型 ID 同样可用。
5. 选择 **创建提供商**。provider 会出现在 **设置 → 模型** 中。
6. 在输入框的模型选择器中选择刚配置的模型。该选择会成为新会话的默认模型；已经发送过请求的会话会保留会话日志中记录的模型。
7. 发送一条测试消息，确认回复来自本地模型。

## 用 YAML 预置

如果希望用户在打开应用之前 provider 就已经存在，或需要使用界面没有暴露的字段（例如 headers 或兼容性开关），可以直接写 YAML。

以下两个文件都接受相同的 provider 行：

- `~/.dsh/profiles/desktop/cordis.patch.yml`：Desktop profile 的用户层，模型页面也会写入这个文件。
- `~/.dsh/cordis.patch.yml`：home patch，作用于所有 profile，适合作为系统镜像的 provider 基线。文件不存在时新建。

下面的 home patch 示例声明了一个无鉴权网关，把它设为新会话的默认模型，并让标题和翻译等任务也使用它：

```yaml
# ~/.dsh/cordis.patch.yml
- insert:
    - id: llm-pi-ai-local-gateway
      name: '@deepseek-ai/dsh-llm-pi-ai/provider'
      config:
        provider: local-gateway
        displayName: Local gateway
        api: openai-completions
        baseURL: http://gateway.internal.example:8000/v1
        headers:
          Authorization: Bearer none
        compat:
          maxTokensField: max_tokens
        models:
          - id: my-model
            name: My model
            contextWindow: 131072
            maxTokens: 8192
            input: [text]
- id: agent-default-model
  config:
    provider: local-gateway
    model: my-model
- id: auxiliary-model
  config:
    model: { provider: local-gateway, model: my-model }
```

如果网关要求密钥，把 `headers` 块换成 `apiKeyEnv: LOCAL_GATEWAY_API_KEY`。密钥有两种提供方式：在 **设置 → 模型** 中为该 provider 卡片填写，DSH 会存储到 `~/.dsh/.credentials.yaml`；或在 `~/.dsh/.env` 中写入 `LOCAL_GATEWAY_API_KEY=...`。凭据解析顺序为已保存的密钥、启动环境、`$cwd/.env`、`$DSH_HOME/.env`。

需要记住的 patch 规则：

- 按 id 覆盖的行会替换原有行的完整 `config`，请保留该行仍然需要的所有字段。
- home patch 提供的 provider 会显示在 **设置 → 模型** 中；页面允许为它填写 API 密钥，但拒绝修改它的其他字段。
- 当 home patch 和模型页面声明同一个 Provider ID 时，生效的是 home patch 中的行。

## 隔离内网注意事项

- **不需要 DeepSeek 账号。** 在 DeepSeek 设置步骤选择 **稍后配置**，然后配置本地 provider。AppImage 已自带运行时，本流程不需要从公网安装插件。
- **辅助任务。** 会话标题、翻译和 Timeline 报告使用辅助模型。默认的 `automatic` 模式在可访问时优先使用 DeepSeek Flash，否则回退到主模型；上面的示例把它固定到本地 provider，避免这些任务尝试查找 DeepSeek 路由。删除 `auxiliary-model` 行即可恢复回退行为。
- **代理绕过。** DSH 通过 `HTTP_PROXY` 和 `HTTPS_PROXY` 发送模型流量。回环地址始终直连；局域网主机必须在 `NO_PROXY` 中列出。使用主机名或域名后缀，例如 `gateway.internal.example` 或 `.internal.example`，可带端口；`192.168.0.0/16` 这样的 CIDR 写法无效。代理变量可以导出到启动环境，也可以放在 `~/.dsh/.env`。详见[在网络代理后运行 DSH](../docs/user/guide/network-proxy.zh.md)。
- **内部证书。** TLS 网关使用内部 CA 时，在启动前导出 `NODE_EXTRA_CA_CERTS=/path/to/ca.pem`。启动器不会从 `.env` 读取这个变量。
- **遥测。** 产品埋点和由反馈触发的会话上传默认开启并直连，在没有外网出口的环境中只会静默失败。要彻底关闭，在启动 AppImage 的环境中设置 `DSH_TELEMETRY_DISABLED=1`。`DSH_*` 变量不能写进 `~/.dsh/.env`。

## 验证与排错

在应用中确认结果：**设置 → 模型** 中出现该 provider 和模型，输入框显示所选模型，发送测试消息能收到回复。

| 现象 | 原因与处理 |
| --- | --- |
| `PI_AI_ERROR: No API key for provider: local-gateway` | 路由没有拿到凭据。在 **设置 → 模型** 填写密钥（无鉴权服务填占位值），或在 YAML 中配置 `Authorization` 请求头。 |
| `MISSING_CREDENTIAL` | `apiKeyEnv` 指向的凭据没有已保存的值或环境变量。在 provider 卡片中填写密钥，或在 `~/.dsh/.env` 中设置该变量。 |
| HTTP 401 或 403 | 网关拒绝了密钥。检查 token 和必需的请求头。 |
| HTTP 404 或 model-not-found 错误 | Base URL 路径、API 协议或模型 ID 与网关不匹配。 |
| 关于输出上限的 HTTP 400 | 网关不接受 `max_completion_tokens`；在路由或模型上设置 `compat.maxTokensField: max_tokens`。 |
| 模型能对话但文件或命令操作失败 | 接口或模型不支持工具调用或流式请求。换用接受 tools 的模型和网关。 |
| **获取可用模型** 失败 | 接口没有模型列表；手动添加模型 ID。 |
| 已有会话仍使用旧模型 | 会话会记录用过的模型；修改默认模型后新建会话。 |
| 没有 **推理等级**（Effort）菜单 | 模型未声明推理等级；在 **模型选项** 中添加，或保持不选择推理档位。 |

更多兼容性开关、推理等级和凭据行为见[模型配置指南](../docs/user/guide/providers.zh.md)和 [`dsh-llm-pi-ai` 配置参考](../docs/config-catalog.zh.md#deepseek-aidsh-llm-pi-ai)。

## 延伸阅读

- [配置模型](../docs/user/guide/providers.zh.md)
- [在网络代理后运行 DSH](../docs/user/guide/network-proxy.zh.md)
- [dsh-llm-pi-ai 包参考](../packages/llm/llm-pi-ai/README.zh.md)
