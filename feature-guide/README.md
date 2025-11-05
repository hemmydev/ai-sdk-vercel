# Vercel AI SDK - Comprehensive Feature Guide

## Table of Contents

1. [Overview](#overview)
2. [Quick Start](#quick-start)
3. [Core Features](#core-features)
4. [Provider Ecosystem](#provider-ecosystem)
5. [Framework Integrations](#framework-integrations)
6. [Advanced Capabilities](#advanced-capabilities)
7. [Use Cases](#use-cases)
8. [Architecture](#architecture)

## Overview

The **Vercel AI SDK** (also known as AI SDK) is a comprehensive TypeScript toolkit designed to help developers build AI-powered applications and agents using popular frameworks and runtimes. It provides a unified, provider-agnostic API that works across 23+ LLM providers and integrates seamlessly with modern web frameworks.

### Key Highlights

- **🎯 Unified API**: Write once, run with any AI provider (OpenAI, Anthropic, Google, etc.)
- **⚡ Streaming-First**: Real-time token streaming for responsive UIs
- **🔧 Tool Calling**: Native support for function calling and tool execution
- **🤖 Agent Framework**: Built-in autonomous agent capabilities with tool loops
- **🎨 Framework Agnostic**: Works with React, Vue, Svelte, Angular, and more
- **📦 Modular Design**: 47+ packages for specific needs
- **🌐 Multimodal**: Text, images, audio, video support
- **🔒 Enterprise-Ready**: Telemetry, observability, and security features

### What Makes It Unique

1. **Provider Abstraction**: Switch between AI providers without rewriting code
2. **Vercel AI Gateway**: Centralized routing, cost management, and failover
3. **UI Components**: Framework-specific hooks and components for chat interfaces
4. **Schema-Driven**: Type-safe structured outputs with Zod/Valibot
5. **Model Context Protocol**: MCP integration for dynamic tool loading
6. **Streaming Everything**: Token, object, and multimodal streaming support

## Quick Start

### Installation

```bash
# Install core package
npm install ai

# Install a provider (e.g., OpenAI)
npm install @ai-sdk/openai

# Install framework integration (optional)
npm install @ai-sdk/react
```

### Basic Text Generation

```typescript
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text } = await generateText({
  model: openai('gpt-4'),
  prompt: 'Explain quantum computing in simple terms.',
});

console.log(text);
```

### Streaming Text

```typescript
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

const result = await streamText({
  model: openai('gpt-4'),
  prompt: 'Write a short story about AI.',
});

for await (const delta of result.textStream) {
  process.stdout.write(delta);
}
```

### Chat UI with React

```typescript
'use client';

import { useChat } from '@ai-sdk/react';

export default function Chat() {
  const { messages, input, handleInputChange, handleSubmit } = useChat();

  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>
          <strong>{m.role}:</strong> {m.content}
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input value={input} onChange={handleInputChange} />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

## Core Features

### 1. Text Generation

The SDK provides multiple functions for text generation:

- **`generateText()`** - Non-streaming text generation with full response
- **`streamText()`** - Real-time streaming text generation

**Features:**
- System prompts and message history
- Temperature and parameter control
- Token usage tracking
- Stop sequences
- Multiple responses (n parameter)

**Example:**
```typescript
const { text, usage, finishReason } = await generateText({
  model: openai('gpt-4'),
  system: 'You are a helpful assistant.',
  messages: [
    { role: 'user', content: 'What is the capital of France?' }
  ],
  temperature: 0.7,
  maxTokens: 100,
});
```

### 2. Structured Output Generation

Generate type-safe structured data using schemas:

- **`generateObject()`** - Non-streaming structured output
- **`streamObject()`** - Streaming structured output with partial updates

**Features:**
- Zod and Valibot schema support
- Automatic JSON validation
- Type inference
- Error recovery and repair

**Example:**
```typescript
import { generateObject } from 'ai';
import { z } from 'zod';

const { object } = await generateObject({
  model: openai('gpt-4'),
  schema: z.object({
    recipe: z.object({
      name: z.string(),
      ingredients: z.array(z.object({
        name: z.string(),
        amount: z.string(),
      })),
      steps: z.array(z.string()),
      prepTime: z.number(),
      cookTime: z.number(),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});

// object is fully typed based on schema
console.log(object.recipe.name);
```

### 3. Tool Calling & Function Execution

Enable AI models to call functions and tools:

**Features:**
- Parameter validation with schemas
- Automatic or manual tool execution
- Multi-step tool loops
- Tool approval workflow (human-in-the-loop)

**Example:**
```typescript
import { generateText, tool } from 'ai';
import { z } from 'zod';

const { text, toolCalls } = await generateText({
  model: openai('gpt-4'),
  prompt: 'What is the weather in San Francisco?',
  tools: {
    getWeather: tool({
      description: 'Get the current weather for a location',
      parameters: z.object({
        location: z.string().describe('City name'),
        unit: z.enum(['celsius', 'fahrenheit']).optional(),
      }),
      execute: async ({ location, unit = 'celsius' }) => {
        // Call weather API
        const weather = await fetchWeather(location, unit);
        return weather;
      },
    }),
  },
});
```

### 4. Agent Framework

Build autonomous agents that can use tools to accomplish tasks:

**Features:**
- Automatic tool loop execution
- Configurable stop conditions
- Step-by-step callbacks
- Full execution history
- Usage aggregation

**Example:**
```typescript
import { ToolLoopAgent } from 'ai';
import { openai } from '@ai-sdk/openai';

const agent = new ToolLoopAgent({
  model: openai('gpt-4'),
  system: 'You are a research assistant with access to search and calculation tools.',
  tools: {
    search: tool({ /* ... */ }),
    calculate: tool({ /* ... */ }),
  },
  maxSteps: 10,
});

const result = await agent.generate({
  messages: [
    { role: 'user', content: 'Research the population of Tokyo and calculate the percentage of Japan\'s total population.' }
  ],
});

// Agent automatically: searches for data → calculates → returns answer
console.log(result.text);
```

### 5. Multimodal Capabilities

#### Image Generation
```typescript
import { generateImage } from 'ai';
import { luma } from '@ai-sdk/luma';

const { image } = await generateImage({
  model: luma.image('photon-1'),
  prompt: 'A serene mountain landscape at sunset',
  size: '1024x1024',
});
```

#### Text-to-Speech
```typescript
import { generateSpeech } from 'ai';
import { elevenlabs } from '@ai-sdk/elevenlabs';

const { audio } = await generateSpeech({
  model: elevenlabs.textToSpeech('eleven_multilingual_v2'),
  text: 'Hello, welcome to our application!',
  voice: 'nova',
});
```

#### Audio Transcription
```typescript
import { transcribe } from 'ai';
import { deepgram } from '@ai-sdk/deepgram';

const { text } = await transcribe({
  model: deepgram.transcription('nova-3'),
  audio: audioFileBuffer,
});
```

#### Vision (Image Understanding)
```typescript
const { text } = await generateText({
  model: openai('gpt-4-vision-preview'),
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'What objects are in this image?' },
        { type: 'image', image: imageUrl },
      ],
    },
  ],
});
```

### 6. Embeddings

Generate vector embeddings for semantic search and similarity:

```typescript
import { embed, embedMany } from 'ai';
import { openai } from '@ai-sdk/openai';

// Single embedding
const { embedding } = await embed({
  model: openai.embedding('text-embedding-3-small'),
  value: 'What is machine learning?',
});

// Batch embeddings
const { embeddings } = await embedMany({
  model: openai.embedding('text-embedding-3-small'),
  values: [
    'Document 1 content',
    'Document 2 content',
    'Document 3 content',
  ],
});
```

## Provider Ecosystem

The AI SDK supports 23+ AI providers out of the box:

### Language Model Providers

| Provider | Package | Models | Special Features |
|----------|---------|--------|------------------|
| OpenAI | `@ai-sdk/openai` | GPT-4, GPT-4 Turbo, GPT-3.5 | Vision, embeddings, reasoning |
| Anthropic | `@ai-sdk/anthropic` | Claude 3.5 Sonnet, Opus, Haiku | Large context, thinking mode |
| Google | `@ai-sdk/google` | Gemini 1.5, 2.0 | Multimodal, code execution |
| Google Vertex | `@ai-sdk/google-vertex` | Vertex AI models | Enterprise GCP |
| Mistral | `@ai-sdk/mistral` | Mistral Large, Medium, Small | Cost-effective |
| Groq | `@ai-sdk/groq` | Mixtral, Llama | Ultra-fast inference |
| Cohere | `@ai-sdk/cohere` | Command R+, Command | Embeddings, reranking |
| Azure OpenAI | `@ai-sdk/azure` | Azure-hosted OpenAI | Enterprise security |
| AWS Bedrock | `@ai-sdk/amazon-bedrock` | Claude, Llama on AWS | Managed AWS service |
| Perplexity | `@ai-sdk/perplexity` | Sonar models | Web search integration |
| xAI | `@ai-sdk/xai` | Grok | Real-time knowledge |
| DeepSeek | `@ai-sdk/deepseek` | DeepSeek models | Latest open models |
| Together AI | `@ai-sdk/togetherai` | 100+ models | Cost-effective inference |
| Fireworks | `@ai-sdk/fireworks` | Various open models | Fast serverless |
| Replicate | `@ai-sdk/replicate` | Community models | Easy deployment |
| HuggingFace | `@ai-sdk/huggingface` | 170k+ models | Open-source access |

### Multimodal Providers

**Speech & Audio:**
- **ElevenLabs** (`@ai-sdk/elevenlabs`) - Text-to-speech, transcription
- **Deepgram** (`@ai-sdk/deepgram`) - Speech transcription
- **AssemblyAI** (`@ai-sdk/assemblyai`) - Transcription with diarization
- **LMNT** (`@ai-sdk/lmnt`) - Speech synthesis
- **RevAI** (`@ai-sdk/revai`) - Audio transcription
- **Gladia** (`@ai-sdk/gladia`) - Transcription services

**Image & Video:**
- **Luma AI** (`@ai-sdk/luma`) - Image generation (Photon models)
- **FAL** (`@ai-sdk/fal`) - Image and video generation
- **Replicate** - Various image/video models

**Specialized:**
- **Hume AI** (`@ai-sdk/hume`) - Emotion and expression analysis

### Provider-Agnostic Usage

One of the SDK's most powerful features is provider abstraction:

```typescript
// Using OpenAI directly
import { openai } from '@ai-sdk/openai';
const result = await generateText({
  model: openai('gpt-4'),
  prompt: 'Hello',
});

// Using Anthropic instead (same code pattern)
import { anthropic } from '@ai-sdk/anthropic';
const result = await generateText({
  model: anthropic('claude-3-5-sonnet-20241022'),
  prompt: 'Hello',
});

// Using Vercel AI Gateway (no import needed)
const result = await generateText({
  model: 'openai/gpt-4', // Provider prefix
  prompt: 'Hello',
});
```

### Vercel AI Gateway

The AI Gateway provides centralized management for AI operations:

**Features:**
- **Cost Routing**: Route to cheapest provider based on task
- **Automatic Failover**: Fallback providers if primary fails
- **Rate Limiting**: Token usage limits per user/key
- **Analytics**: Usage tracking and cost monitoring
- **Caching**: Response caching for identical requests
- **Authentication**: OIDC and API key management

**Usage:**
```typescript
// No provider-specific imports needed
const { text } = await generateText({
  model: 'openai/gpt-4', // Routes through gateway
  prompt: 'Hello world',
});
```

## Framework Integrations

The SDK provides first-class integrations for popular web frameworks:

### React (`@ai-sdk/react`)

**Hooks:**

#### `useChat` - Multi-turn Chat Interface
```typescript
import { useChat } from '@ai-sdk/react';

export default function ChatComponent() {
  const {
    messages,
    input,
    handleInputChange,
    handleSubmit,
    isLoading,
    error,
    reload,
    stop,
  } = useChat({
    api: '/api/chat',
    initialMessages: [],
    onFinish: (message) => console.log('Done:', message),
  });

  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>
          <strong>{m.role}:</strong> {m.content}
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input value={input} onChange={handleInputChange} />
        <button type="submit" disabled={isLoading}>Send</button>
      </form>
    </div>
  );
}
```

#### `useCompletion` - Single-turn Completion
```typescript
import { useCompletion } from '@ai-sdk/react';

export default function Completion() {
  const { completion, complete, isLoading } = useCompletion({
    api: '/api/completion',
  });

  return (
    <div>
      <button onClick={() => complete('Write a haiku')}>
        Generate Haiku
      </button>
      <p>{completion}</p>
    </div>
  );
}
```

#### `useObject` - Streaming Structured Objects
```typescript
import { useObject } from '@ai-sdk/react';

export default function RecipeGenerator() {
  const { object, submit, isLoading } = useObject({
    api: '/api/generate-recipe',
    schema: recipeSchema,
  });

  return (
    <div>
      <button onClick={() => submit('lasagna')}>
        Generate Recipe
      </button>
      {object && (
        <div>
          <h2>{object.recipe.name}</h2>
          <ul>
            {object.recipe.ingredients.map((i, idx) => (
              <li key={idx}>{i.amount} {i.name}</li>
            ))}
          </ul>
        </div>
      )}
    </div>
  );
}
```

**Features:**
- Automatic message state management
- File upload support
- Optimistic updates
- Error handling
- Streaming support
- Tool call rendering

### Vue.js (`@ai-sdk/vue`)

**Composables** (Composition API):

```typescript
<script setup>
import { useChat } from '@ai-sdk/vue';

const { messages, input, submit, isLoading } = useChat({
  api: '/api/chat',
});

const handleSubmit = (e) => {
  e.preventDefault();
  submit();
};
</script>

<template>
  <div>
    <div v-for="m in messages" :key="m.id">
      <strong>{{ m.role }}:</strong> {{ m.content }}
    </div>

    <form @submit="handleSubmit">
      <input v-model="input" />
      <button :disabled="isLoading">Send</button>
    </form>
  </div>
</template>
```

### Svelte (`@ai-sdk/svelte`)

**Stores** (Svelte Stores):

```svelte
<script>
  import { useChat } from '@ai-sdk/svelte';

  const { messages, input, handleSubmit, isLoading } = useChat({
    api: '/api/chat'
  });
</script>

<div>
  {#each $messages as message}
    <div>
      <strong>{message.role}:</strong> {message.content}
    </div>
  {/each}

  <form on:submit={handleSubmit}>
    <input bind:value={$input} disabled={$isLoading} />
    <button type="submit" disabled={$isLoading}>Send</button>
  </form>
</div>
```

### Angular (`@ai-sdk/angular`)

**Classes with Signals**:

```typescript
import { Component } from '@angular/core';
import { Chat } from '@ai-sdk/angular';

@Component({
  selector: 'app-chat',
  template: `
    <div>
      @for (message of chat.messages(); track message.id) {
        <div>
          <strong>{{ message.role }}:</strong> {{ message.content }}
        </div>
      }

      <form (submit)="handleSubmit($event)">
        <input [(ngModel)]="input" [disabled]="chat.isLoading()" />
        <button type="submit" [disabled]="chat.isLoading()">Send</button>
      </form>
    </div>
  `
})
export class ChatComponent {
  chat = new Chat({ api: '/api/chat' });
  input = '';

  handleSubmit(event: Event) {
    event.preventDefault();
    this.chat.append({ role: 'user', content: this.input });
    this.input = '';
  }
}
```

### React Server Components (`@ai-sdk/rsc`)

Stream AI responses directly from React Server Components:

```typescript
import { createStreamableUI } from '@ai-sdk/rsc';

export async function generateResponse(input: string) {
  const ui = createStreamableUI();

  (async () => {
    const result = await streamText({
      model: openai('gpt-4'),
      prompt: input,
    });

    for await (const delta of result.textStream) {
      ui.update(<div>{delta}</div>);
    }

    ui.done();
  })();

  return ui.value;
}
```

## Advanced Capabilities

### 1. Model Context Protocol (MCP)

The SDK supports MCP for dynamic tool and resource loading:

```typescript
import { createMCPClient } from '@ai-sdk/mcp';

const mcpClient = await createMCPClient({
  command: 'npx',
  args: ['-y', '@modelcontextprotocol/server-filesystem', '/workspace'],
});

const tools = await mcpClient.getTools();
const resources = await mcpClient.getResources();

const result = await generateText({
  model: openai('gpt-4'),
  tools,
  prompt: 'Read the README file',
});
```

**MCP Features:**
- Dynamic tool discovery
- Resource access (files, databases, APIs)
- Server communication
- Transport abstraction (stdio, HTTP)

### 2. Telemetry & Observability

Built-in OpenTelemetry support for monitoring:

```typescript
import { openai } from '@ai-sdk/openai';

const result = await generateText({
  model: openai('gpt-4'),
  prompt: 'Hello',
  experimental_telemetry: {
    isEnabled: true,
    functionId: 'my-function',
    metadata: {
      userId: '123',
      sessionId: 'abc',
    },
  },
});

// Automatic span recording:
// - Model calls
// - Token usage (input/output/cached)
// - Latency
// - Tool executions
// - Errors
```

### 3. Middleware & Customization

Customize request/response handling:

```typescript
import { openai } from '@ai-sdk/openai';

const customOpenAI = openai.provider({
  middleware: {
    fetch: async (url, options) => {
      // Add custom headers, logging, etc.
      console.log('Request:', url);
      const response = await fetch(url, options);
      console.log('Response:', response.status);
      return response;
    },
  },
});
```

### 4. Response Caching

Reduce costs and latency with caching:

```typescript
const { text } = await generateText({
  model: openai('gpt-4'),
  prompt: 'Explain quantum mechanics',
  experimental_cache: {
    enabled: true,
    ttl: 3600, // 1 hour
  },
});
```

### 5. Multi-modal Message Types

Send rich content in messages:

```typescript
const { text } = await generateText({
  model: openai('gpt-4-vision'),
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'Describe these images' },
        { type: 'image', image: imageUrl1 },
        { type: 'image', image: imageUrl2 },
      ],
    },
  ],
});
```

### 6. Tool Approval Workflow

Implement human-in-the-loop for sensitive operations:

```typescript
const { text } = await generateText({
  model: openai('gpt-4'),
  tools: {
    deleteDatabase: tool({
      description: 'Delete a database',
      parameters: z.object({ dbName: z.string() }),
      execute: async ({ dbName }) => {
        // Dangerous operation
        await db.delete(dbName);
      },
    }),
  },
  onToolApproval: async (toolCall) => {
    // Ask user for approval
    const approved = await askUser(`Approve ${toolCall.toolName}?`);
    return approved ? 'approved' : 'denied';
  },
});
```

### 7. Streaming with Full Context

Access complete step information during streaming:

```typescript
const result = await streamText({
  model: openai('gpt-4'),
  prompt: 'Tell a story',
  tools: { /* ... */ },
});

for await (const delta of result.fullStream) {
  switch (delta.type) {
    case 'text-delta':
      console.log('Text:', delta.textDelta);
      break;
    case 'tool-call':
      console.log('Tool:', delta.toolName, delta.args);
      break;
    case 'tool-result':
      console.log('Result:', delta.result);
      break;
    case 'finish':
      console.log('Done:', delta.finishReason);
      break;
  }
}
```

## Use Cases

### 1. Chatbots & Conversational AI

Build intelligent chatbots with memory and context:

```typescript
// API Route
export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = await streamText({
    model: openai('gpt-4'),
    messages,
    system: 'You are a helpful customer support agent.',
  });

  return result.toDataStreamResponse();
}

// Frontend
const { messages } = useChat({ api: '/api/chat' });
```

### 2. Code Generation & Documentation

Generate code and technical documentation:

```typescript
const { object } = await generateObject({
  model: openai('gpt-4'),
  schema: z.object({
    code: z.string(),
    documentation: z.string(),
    tests: z.array(z.string()),
    dependencies: z.array(z.string()),
  }),
  prompt: 'Create a REST API endpoint for user authentication',
});
```

### 3. Content Creation

Generate articles, summaries, and creative content:

```typescript
const { text } = await generateText({
  model: anthropic('claude-3-5-sonnet-20241022'),
  prompt: 'Write a technical blog post about microservices architecture',
  maxTokens: 2000,
});
```

### 4. Data Extraction & Transformation

Extract structured data from unstructured text:

```typescript
const { object } = await generateObject({
  model: openai('gpt-4'),
  schema: z.object({
    contacts: z.array(z.object({
      name: z.string(),
      email: z.string(),
      phone: z.string().optional(),
      company: z.string().optional(),
    })),
  }),
  prompt: `Extract contact information from this email: ${emailContent}`,
});
```

### 5. Semantic Search

Build search engines with embeddings:

```typescript
// Generate embeddings for documents
const { embeddings } = await embedMany({
  model: openai.embedding('text-embedding-3-small'),
  values: documents.map(d => d.content),
});

// Store embeddings in vector database
await vectorDB.insert(embeddings);

// Search with query embedding
const { embedding: queryEmbedding } = await embed({
  model: openai.embedding('text-embedding-3-small'),
  value: userQuery,
});

const results = await vectorDB.search(queryEmbedding);
```

### 6. Autonomous Agents

Create agents that complete multi-step tasks:

```typescript
const researchAgent = new ToolLoopAgent({
  model: openai('gpt-4'),
  system: 'You are a research assistant.',
  tools: {
    webSearch: tool({ /* ... */ }),
    readWebpage: tool({ /* ... */ }),
    saveToFile: tool({ /* ... */ }),
  },
});

const result = await researchAgent.generate({
  messages: [{
    role: 'user',
    content: 'Research the latest developments in quantum computing and save a summary',
  }],
});
```

### 7. Image & Video Generation

Create visual content:

```typescript
const { image } = await generateImage({
  model: luma.image('photon-1'),
  prompt: 'A futuristic city skyline at night with neon lights',
  aspectRatio: '16:9',
});

// Display or save image
fs.writeFileSync('output.png', Buffer.from(image, 'base64'));
```

### 8. Voice Interfaces

Build voice-enabled applications:

```typescript
// Speech-to-text
const { text } = await transcribe({
  model: deepgram.transcription('nova-3'),
  audio: audioInput,
});

// Process with LLM
const { text: response } = await generateText({
  model: openai('gpt-4'),
  prompt: text,
});

// Text-to-speech
const { audio } = await generateSpeech({
  model: elevenlabs.textToSpeech('eleven_multilingual_v2'),
  text: response,
});
```

### 9. Document Analysis

Analyze documents with vision models:

```typescript
const { text } = await generateText({
  model: openai('gpt-4-vision'),
  messages: [{
    role: 'user',
    content: [
      { type: 'text', text: 'Analyze this invoice and extract key information' },
      { type: 'image', image: invoiceImageUrl },
    ],
  }],
});
```

### 10. RAG (Retrieval Augmented Generation)

Build knowledge-based systems:

```typescript
// 1. Embed and store documents
const { embeddings } = await embedMany({
  model: openai.embedding('text-embedding-3-small'),
  values: knowledgeBase,
});
await vectorDB.insert(embeddings);

// 2. Retrieve relevant context
const { embedding } = await embed({
  model: openai.embedding('text-embedding-3-small'),
  value: userQuestion,
});
const relevantDocs = await vectorDB.search(embedding, limit: 5);

// 3. Generate response with context
const { text } = await generateText({
  model: openai('gpt-4'),
  system: `Answer based on this context: ${relevantDocs.join('\n')}`,
  prompt: userQuestion,
});
```

## Architecture

### Package Structure

```
ai-sdk-vercel/
├── packages/
│   ├── ai/                    # Core SDK
│   ├── provider/              # Provider interfaces
│   ├── provider-utils/        # Shared utilities
│   ├── gateway/               # Vercel AI Gateway
│   │
│   ├── openai/                # OpenAI provider
│   ├── anthropic/             # Anthropic provider
│   ├── google/                # Google AI provider
│   ├── [20+ more providers]   # Other providers
│   │
│   ├── react/                 # React hooks
│   ├── vue/                   # Vue composables
│   ├── svelte/                # Svelte stores
│   ├── angular/               # Angular components
│   ├── rsc/                   # React Server Components
│   │
│   ├── mcp/                   # Model Context Protocol
│   ├── langchain/             # LangChain integration
│   └── llamaindex/            # LlamaIndex integration
│
└── examples/                  # 23+ example projects
    ├── next-openai/
    ├── next-agent/
    ├── ai-core/
    └── [20+ more examples]
```

### Dependency Flow

```
┌──────────────────────────────────────────────┐
│            Application Code                   │
└──────────────────┬───────────────────────────┘
                   ↓
┌──────────────────────────────────────────────┐
│         AI SDK Core (ai package)             │
│  generateText, streamText, generateObject,   │
│  generateImage, embed, transcribe, Agent     │
└──────────┬───────────────────────────────────┘
           ↓
     ┌─────┴──────┐
     ↓            ↓
┌─────────┐  ┌────────────┐
│Provider │  │  Gateway   │
│ Modules │  │  (Vercel)  │
└─────────┘  └────────────┘
     ↓             ↓
┌──────────────────────────┐
│    AI Provider APIs       │
│  OpenAI, Anthropic, etc. │
└──────────────────────────┘
```

### Request Flow

```
1. User Code
   ↓
2. AI SDK Core Function (generateText, etc.)
   ↓
3. Provider Adapter (transforms request)
   ↓
4. Gateway (optional, routing/caching/auth)
   ↓
5. AI Provider API (OpenAI, Anthropic, etc.)
   ↓
6. Response Processing (streaming, validation)
   ↓
7. Return to User Code (with types)
```

## Getting Help

- **Documentation**: https://ai-sdk.dev/docs
- **API Reference**: https://ai-sdk.dev/docs/reference
- **GitHub**: https://github.com/vercel/ai
- **Discussions**: https://github.com/vercel/ai/discussions
- **Discord**: Vercel Community Discord

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines.

## License

Apache-2.0

---

**Last Updated**: November 2025
**SDK Version**: v6.0.0-beta.93
