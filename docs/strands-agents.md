# Strands Agents with bf16.ai

[Strands Agents](https://strandsagents.com) is an open-source SDK for building AI agents in Python and TypeScript.
[bf16.ai](https://bf16.ai) is an OpenAI-compatible API for open-weight models (DeepSeek V4.1 Flash, Kimi K3.1 Pro,
Qwen4, GLM-5.3) and `bf16/auto*` routers, with 1M-token context, prepaid USD billing and Zero Data Retention.

Strands talks to bf16.ai through its built-in OpenAI provider. There is no separate package to install: point the
provider at `https://api.bf16.ai/v1` and pass your bf16.ai key.

## Install

Python:

```bash
pip install 'strands-agents[openai]'
```

TypeScript:

```bash
npm install @strands-agents/sdk openai
```

## Get a key

Create a key at https://bf16.ai/dashboard/keys and export it. Keys start with `sk-bf16-v1-`.

```bash
export BF16_API_KEY="sk-bf16-v1-..."
```

## Run an agent

Python:

```python
import os

from strands import Agent
from strands.models.openai import OpenAIModel

model = OpenAIModel(
    client_args={
        "api_key": os.environ["BF16_API_KEY"],
        "base_url": "https://api.bf16.ai/v1",
    },
    model_id="bf16/auto",  # any id from https://bf16.ai/models
)

agent = Agent(model=model)
response = agent("Explain tool calling in one sentence.")
print(response)
```

TypeScript:

```typescript
import { Agent } from '@strands-agents/sdk'
import { OpenAIModel } from '@strands-agents/sdk/models/openai'

const model = new OpenAIModel({
  api: 'chat',
  apiKey: process.env.BF16_API_KEY,
  clientConfig: {
    baseURL: 'https://api.bf16.ai/v1',
  },
  modelId: 'bf16/auto', // any id from https://bf16.ai/models
})

const agent = new Agent({ model })
const response = await agent.invoke('Explain tool calling in one sentence.')
console.log(response)
```

## Tools

Strands tools work as usual. Every bf16.ai model supports tool calling:

```python
from strands import Agent, tool


@tool
def get_weather(city: str) -> str:
    """Return the weather for a city."""
    return f"It is sunny and 21 C in {city}."


agent = Agent(model=model, tools=[get_weather])
agent("What is the weather in Lisbon? Use the tool.")
```

## Streaming

```python
import asyncio


async def main():
    agent = Agent(model=model, callback_handler=None)
    async for event in agent.stream_async("Count from 1 to 5, comma separated."):
        if "data" in event:
            print(event["data"], end="", flush=True)


asyncio.run(main())
```

## Pick a model

List the live catalog without a key with `GET https://api.bf16.ai/v1/models`, or browse https://bf16.ai/models.

| Model id | Use it for |
| --- | --- |
| `bf16/auto` | Balanced router, the default above |
| `bf16/auto:fast`, `bf16/auto:coding`, `bf16/auto:reasoning` | Routers tuned for latency, coding agents, or reasoning |
| `deepseek/deepseek-v4.1-flash-uncensored` | Low-cost long-context coding and research |
| `moonshotai/kimi-k3.1-pro-uncensored` | Hardest agent and security-review tasks; highest output price |
| `qwen/qwen4-35b-a3b-uncensored` | Cheapest option for high-volume tool loops |
| `zai-org/glm-5.3-uncensored` | Text-only; the other models also accept images |
| `zai-org/glm-5.4-uncensored` | Text and images; slower output than GLM-5.3. Reasoning is `low`, `high` or `max` and cannot be turned off |

All models have a 1M-token context window. For other model settings, see the Strands
[OpenAI provider guide](https://strandsagents.com/docs/user-guide/sdk/model-providers/openai/).

## Checked

On 2026-12-11 with `strands-agents` 1.69.0 (Python) and `@strands-agents/sdk` 1.28.0 (TypeScript):

- Both "Run an agent" examples reach `https://api.bf16.ai/v1/chat/completions` with Bearer auth (a placeholder key
  returns 401 `invalid_api_key`).
- The Python plain call, tool call and streaming examples complete against a local OpenAI-compatible stub of the same
  API shape.

## Links

- bf16.ai docs: https://bf16.ai/docs
- bf16.ai models and pricing: https://bf16.ai/models, https://bf16.ai/pricing
- bf16.ai error guides: https://bf16.ai/docs/errors
- OpenAPI spec for the bf16.ai API: [openapi.yaml](../openapi.yaml)
- Strands Agents docs: https://strandsagents.com/docs/
