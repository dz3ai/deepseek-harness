# Local model services and gateways

English | [中文](README.zh.md)

This guide connects a Linux x64 desktop AppImage from this fork to a local model service or gateway, including an isolated intranet that cannot reach DeepSeek or public model providers. It targets the Desktop profile at `~/.dsh/profiles/desktop`; the same provider settings apply to any DSH profile. The upstream [models guide](../docs/user/guide/providers.md) owns the complete reference for providers, models, credentials, and compatibility fields.

## Prepare the endpoint

Collect these values from the service operator before starting:

| Item | Example | Use |
| --- | --- | --- |
| Base URL | `http://gateway.internal.example:8000/v1` | Endpoint root; the required path depends on the protocol (see below). |
| API protocol | OpenAI Chat Completions | One of the four protocols DSH accepts for a custom provider. |
| Model ID | `my-model` | The exact id the gateway expects in a request, not the display name. |
| Credential | none, or a gateway token | Needed when the gateway checks an authorization or API-key header. |
| Limits | context window 131072, max output 8192 | The server's actual limits; they drive context management and the output cap. |

The endpoint must accept streaming requests and the tool definitions DSH sends in agent sessions. The model should support tool calling for actions that read files or run commands. A gateway that serves several protocols needs one provider per protocol.

## Protocol and base URL

One provider speaks one protocol. Select the **API protocol** that matches the gateway and enter the **API address** in the form the protocol expects:

| Protocol | Stored value | Base URL |
| --- | --- | --- |
| OpenAI Chat Completions | `openai-completions` | `http://gateway.internal.example:8000/v1` |
| OpenAI Responses | `openai-responses` | `http://gateway.internal.example:8000/v1` |
| Anthropic Messages | `anthropic-messages` | `http://gateway.internal.example:8000` (the client appends `/v1/messages`) |
| Gemini API | `google-generative-ai` | `http://gateway.internal.example:8000/v1beta` (include the API version) |

## Configure in the app

1. On first launch, if the app asks for a DeepSeek API key, choose **Configure later**. A local provider needs no DeepSeek account or internet access.
2. Open **Settings → Models** and choose **Add model provider**.
3. Select **Custom model API**.
4. Fill the form:
   - **Provider ID**: a lowercase identifier such as `local-gateway`. It is permanent and provides the base for the credential name.
   - **Display name**: a label such as `Local gateway`.
   - **API address** and **API protocol**: match the gateway, as described under **Protocol and base URL** above.
   - **API key**: enter the gateway's key, or a placeholder such as `none` when the server accepts any value. OpenAI-compatible requests require an auth header, and a Gemini API route always requires a key; without one the request fails before it reaches the server.
   - **Models**: choose **Add model** and set **Model ID**, **Context window**, **Max output tokens**, **Input types**, and **Reasoning levels** for models that support them. Use real limits; the provider defaults of 1,000,000 context and 128,000 output exceed most local models.
   - Choose **Fetch available models** to query the gateway's listing. Gateways without a listing endpoint work when the model IDs are entered by hand.
5. Choose **Create provider**. The provider appears under **Settings → Models**.
6. Open the model picker in the composer and choose the model. The choice becomes the default for new sessions; sessions that already sent a request keep the model recorded in their session.
7. Send a short test message and confirm the reply comes from the local model.

## Preconfigure with YAML

Use YAML when the provider must exist before the user opens the app, or when the Models page does not expose a needed field such as headers or compatibility switches.

Two files accept the same provider row:

- `~/.dsh/profiles/desktop/cordis.patch.yml`: the Desktop profile's user layer, which the Models page also writes.
- `~/.dsh/cordis.patch.yml`: the home patch, applied to every profile and usable as a machine image's provider baseline. Create it when absent.

The following home-patch file declares a keyless gateway, makes it the default for new sessions, and sends title and translation tasks to it:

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

For a gateway that requires a key, replace the `headers` block with `apiKeyEnv: LOCAL_GATEWAY_API_KEY`. Supply the value by typing the key into the provider's card in **Settings → Models**, which stores it in `~/.dsh/.credentials.yaml`, or by adding `LOCAL_GATEWAY_API_KEY=...` to `~/.dsh/.env`. Credential resolution prefers the stored key, then the launch environment, then `$cwd/.env`, then `$DSH_HOME/.env`.

Patch rules to remember:

- An id-targeted row replaces the complete `config` of the existing row, so keep every field that row still needs.
- Providers from the home patch stay visible in **Settings → Models**; the page accepts an API key for them but refuses changes to their other fields.
- When the home patch and the Models page declare the same Provider ID, the home-patch row is the one in effect.

## Isolated network notes

- **No DeepSeek account is required.** Choose **Configure later** at the DeepSeek setup step and configure the local provider. The AppImage bundles its runtime; installing plugins from the public registry is not part of this setup.
- **Auxiliary tasks.** Session titles, translation, and Timeline reports use the auxiliary model. Its default `automatic` mode prefers DeepSeek Flash when reachable and falls back to the primary model; the example above fixes it to the local provider so those tasks do not look for a DeepSeek route. Remove the `auxiliary-model` row to restore the fallback.
- **Proxy bypass.** DSH sends LLM traffic through `HTTP_PROXY` and `HTTPS_PROXY`. Loopback is always direct; a gateway on a LAN host must be named in `NO_PROXY`. Use host names or suffixes such as `gateway.internal.example` or `.internal.example`, optionally with a port; CIDR entries such as `192.168.0.0/16` have no effect. Proxy variables may be exported or placed in `~/.dsh/.env`. See [Run DSH behind a network proxy](../docs/user/guide/network-proxy.md).
- **Internal certificate.** When a TLS gateway uses an internal CA, export `NODE_EXTRA_CA_CERTS=/path/to/ca.pem` before launching. The launcher does not read this variable from `.env`.
- **Telemetry.** Product analytics and feedback-triggered session uploads are enabled by default and connect directly, so they fail harmlessly without egress. To stop them at launch, set `DSH_TELEMETRY_DISABLED=1` in the environment that starts the AppImage. `DSH_*` names are rejected in `~/.dsh/.env`.

## Verify and troubleshoot

Check the result in the app: the provider and model appear under **Settings → Models**, the composer shows the selected model, and a test message receives a reply.

| Symptom | Cause and fix |
| --- | --- |
| `PI_AI_ERROR: No API key for provider: local-gateway` | No credential reached the route. Enter the key (or a placeholder) in **Settings → Models**, or set an `Authorization` header in YAML. |
| `MISSING_CREDENTIAL` | `apiKeyEnv` names a credential with no stored value or environment variable. Type the key into the provider card, or set the variable in `~/.dsh/.env`. |
| HTTP 401 or 403 | The gateway rejected the key. Check the token and any required headers. |
| HTTP 404 or a model-not-found error | The base URL path, API protocol, or Model ID does not match the gateway. |
| HTTP 400 about the output limit | The gateway rejects `max_completion_tokens`; set `compat.maxTokensField: max_tokens` on the route or model. |
| The model runs but file or command actions fail | The endpoint or model does not support tool calling or streaming. Use a model and gateway that accept tools. |
| **Fetch available models** fails | The endpoint has no model listing; add the model IDs by hand. |
| An existing session keeps the old model | Sessions record the model they used; start a new session after changing the default. |
| The **Effort** menu is missing | The model declares no reasoning levels; add them in **Model options** or omit the effort choice. |

More compatibility switches, reasoning levels, and credential behavior are documented in the [models guide](../docs/user/guide/providers.md) and the [`dsh-llm-pi-ai` configuration reference](../docs/config-catalog.md#deepseek-aidsh-llm-pi-ai).

## Further reading

- [Configure models](../docs/user/guide/providers.md)
- [Run DSH behind a network proxy](../docs/user/guide/network-proxy.md)
- [dsh-llm-pi-ai package reference](../packages/llm/llm-pi-ai/README.md)
