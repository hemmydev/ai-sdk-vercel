# AI SDK Quick Reference

## Installation

```bash
# Core package
npm install ai

# Providers (choose one or more)
npm install @ai-sdk/openai
npm install @ai-sdk/anthropic
npm install @ai-sdk/google
npm install @ai-sdk/mistral

# Framework integration (optional)
npm install @ai-sdk/react      # React
npm install @ai-sdk/vue        # Vue.js
npm install @ai-sdk/svelte     # Svelte
npm install @ai-sdk/angular    # Angular

# Schema validation
npm install zod
```

## Core Functions

### Text Generation

```typescript
import { generateText, streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

// Non-streaming
const { text } = await generateText({
  model: openai('gpt-4'),
  prompt: 'Your prompt',
});

// Streaming
const result = await streamText({
  model: openai('gpt-4'),
  prompt: 'Your prompt',
});

for await (const delta of result.textStream) {
  process.stdout.write(delta);
}
```

### Structured Output

```typescript
import { generateObject, streamObject } from 'ai';
import { z } from 'zod';

// Non-streaming
const { object } = await generateObject({
  model: openai('gpt-4'),
  schema: z.object({
    name: z.string(),
    age: z.number(),
  }),
  prompt: 'Generate a person',
});

// Streaming
const { partialObjectStream } = await streamObject({
  model: openai('gpt-4'),
  schema: z.object({ /* ... */ }),
  prompt: 'Generate data',
});

for await (const partial of partialObjectStream) {
  console.log(partial);
}
```

### Tool Calling

```typescript
import { generateText, tool } from 'ai';
import { z } from 'zod';

const { text } = await generateText({
  model: openai('gpt-4'),
  prompt: 'What is the weather?',
  tools: {
    getWeather: tool({
      description: 'Get weather for location',
      parameters: z.object({
        location: z.string(),
      }),
      execute: async ({ location }) => {
        // Your implementation
        return { temperature: 72, condition: 'sunny' };
      },
    }),
  },
});
```

### Embeddings

```typescript
import { embed, embedMany } from 'ai';

// Single embedding
const { embedding } = await embed({
  model: openai.embedding('text-embedding-3-small'),
  value: 'Text to embed',
});

// Batch embeddings
const { embeddings } = await embedMany({
  model: openai.embedding('text-embedding-3-small'),
  values: ['text 1', 'text 2', 'text 3'],
});
```

### Image Generation

```typescript
import { generateImage } from 'ai';
import { luma } from '@ai-sdk/luma';

const { image } = await generateImage({
  model: luma.image('photon-1'),
  prompt: 'A beautiful landscape',
  size: '1024x1024',
});
```

### Speech Synthesis

```typescript
import { generateSpeech } from 'ai';
import { elevenlabs } from '@ai-sdk/elevenlabs';

const { audio } = await generateSpeech({
  model: elevenlabs.textToSpeech('eleven_multilingual_v2'),
  text: 'Hello world',
  voice: 'nova',
});
```

### Audio Transcription

```typescript
import { transcribe } from 'ai';
import { deepgram } from '@ai-sdk/deepgram';

const { text } = await transcribe({
  model: deepgram.transcription('nova-3'),
  audio: audioBuffer,
});
```

## Agents

```typescript
import { ToolLoopAgent, tool } from 'ai';

const agent = new ToolLoopAgent({
  model: openai('gpt-4'),
  system: 'You are a helpful assistant',
  tools: {
    search: tool({ /* ... */ }),
    calculate: tool({ /* ... */ }),
  },
  maxSteps: 10,
});

const result = await agent.generate({
  messages: [
    { role: 'user', content: 'Research quantum computing' }
  ],
});
```

## Framework Integrations

### React

```typescript
import { useChat, useCompletion, useObject } from '@ai-sdk/react';

// Chat
const { messages, input, handleSubmit } = useChat({
  api: '/api/chat',
});

// Completion
const { completion, complete, isLoading } = useCompletion({
  api: '/api/completion',
});

// Structured Object
const { object, submit } = useObject({
  api: '/api/object',
  schema: yourSchema,
});
```

### Vue

```typescript
<script setup>
import { useChat } from '@ai-sdk/vue';

const { messages, input, submit, isLoading } = useChat({
  api: '/api/chat',
});
</script>
```

### Svelte

```svelte
<script>
  import { useChat } from '@ai-sdk/svelte';

  const { messages, input, handleSubmit, isLoading } = useChat({
    api: '/api/chat'
  });
</script>

{#each $messages as message}
  <div>{message.content}</div>
{/each}
```

### Angular

```typescript
import { Chat } from '@ai-sdk/angular';

export class ChatComponent {
  chat = new Chat({ api: '/api/chat' });

  handleSubmit() {
    this.chat.append({
      role: 'user',
      content: this.input,
    });
  }
}
```

## API Routes

### Next.js App Router

```typescript
// app/api/chat/route.ts
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = await streamText({
    model: openai('gpt-4'),
    messages,
  });

  return result.toDataStreamResponse();
}
```

### Express

```typescript
import express from 'express';
import { streamText } from 'ai';

app.post('/api/chat', async (req, res) => {
  const { messages } = req.body;

  const result = await streamText({
    model: openai('gpt-4'),
    messages,
  });

  result.pipeDataStreamToResponse(res);
});
```

## Common Patterns

### Messages Format

```typescript
const messages = [
  { role: 'system', content: 'You are a helpful assistant' },
  { role: 'user', content: 'Hello!' },
  { role: 'assistant', content: 'Hi! How can I help?' },
  { role: 'user', content: 'Tell me a joke' },
];
```

### Multimodal Messages

```typescript
const messages = [
  {
    role: 'user',
    content: [
      { type: 'text', text: 'Describe this image' },
      { type: 'image', image: imageUrl },
    ],
  },
];
```

### Model Parameters

```typescript
const result = await generateText({
  model: openai('gpt-4'),
  prompt: 'Your prompt',
  temperature: 0.7,        // 0-2, default 1
  maxTokens: 1000,         // Max output tokens
  topP: 0.9,               // Nucleus sampling
  frequencyPenalty: 0.5,   // -2 to 2
  presencePenalty: 0.5,    // -2 to 2
  stopSequences: ['\n\n'], // Stop generation at these
});
```

### Error Handling

```typescript
try {
  const { text } = await generateText({
    model: openai('gpt-4'),
    prompt: 'Your prompt',
    maxRetries: 3,
  });
} catch (error) {
  if (error.name === 'AI_APICallError') {
    console.error('API Error:', error.statusCode, error.message);
  }
}
```

### Streaming Response Types

```typescript
const result = await streamText({
  model: openai('gpt-4'),
  prompt: 'Tell a story',
});

// Text only
for await (const text of result.textStream) {
  console.log(text);
}

// Full stream with metadata
for await (const delta of result.fullStream) {
  switch (delta.type) {
    case 'text-delta':
      console.log('Text:', delta.textDelta);
      break;
    case 'tool-call':
      console.log('Tool:', delta.toolName);
      break;
    case 'tool-result':
      console.log('Result:', delta.result);
      break;
    case 'finish':
      console.log('Finish:', delta.finishReason);
      break;
  }
}
```

## Provider Import Patterns

```typescript
// OpenAI
import { openai } from '@ai-sdk/openai';
const model = openai('gpt-4');

// Anthropic
import { anthropic } from '@ai-sdk/anthropic';
const model = anthropic('claude-3-5-sonnet-20241022');

// Google
import { google } from '@ai-sdk/google';
const model = google('gemini-1.5-pro');

// Mistral
import { mistral } from '@ai-sdk/mistral';
const model = mistral('mistral-large-latest');

// Groq
import { groq } from '@ai-sdk/groq';
const model = groq('mixtral-8x7b-32768');

// Via Gateway
const model = 'openai/gpt-4'; // String format
```

## Environment Variables

```bash
# OpenAI
OPENAI_API_KEY=sk-...

# Anthropic
ANTHROPIC_API_KEY=sk-ant-...

# Google
GOOGLE_GENERATIVE_AI_API_KEY=...

# Mistral
MISTRAL_API_KEY=...

# Groq
GROQ_API_KEY=...

# Azure OpenAI
AZURE_OPENAI_API_KEY=...
AZURE_OPENAI_ENDPOINT=...

# AWS Bedrock
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=...
```

## Schema Validation

### Zod

```typescript
import { z } from 'zod';

const schema = z.object({
  name: z.string(),
  age: z.number().min(0).max(120),
  email: z.string().email(),
  role: z.enum(['admin', 'user']),
  tags: z.array(z.string()),
  metadata: z.record(z.string()),
  address: z.object({
    street: z.string(),
    city: z.string(),
    zip: z.string(),
  }).optional(),
});
```

### Valibot

```typescript
import * as v from 'valibot';

const schema = v.object({
  name: v.string(),
  age: v.number(),
  email: v.pipe(v.string(), v.email()),
});
```

## Tool Definition Patterns

### Basic Tool

```typescript
const myTool = tool({
  description: 'Tool description',
  parameters: z.object({
    param1: z.string(),
    param2: z.number().optional(),
  }),
  execute: async ({ param1, param2 }) => {
    // Implementation
    return result;
  },
});
```

### Tool with Validation

```typescript
const validateTool = tool({
  description: 'Validated tool',
  parameters: z.object({
    email: z.string().email(),
    age: z.number().min(18),
  }),
  execute: async ({ email, age }) => {
    // Parameters are already validated
    return { valid: true };
  },
});
```

### Dynamic Tool

```typescript
import { dynamicTool } from 'ai';

const dynamicTools = dynamicTool({
  description: 'Call any API endpoint',
  parameters: z.object({
    endpoint: z.string(),
    method: z.enum(['GET', 'POST']),
    data: z.any().optional(),
  }),
});
```

## Usage Tracking

```typescript
const { text, usage } = await generateText({
  model: openai('gpt-4'),
  prompt: 'Your prompt',
});

console.log({
  promptTokens: usage.promptTokens,
  completionTokens: usage.completionTokens,
  totalTokens: usage.totalTokens,
});
```

## Telemetry

```typescript
const result = await generateText({
  model: openai('gpt-4'),
  prompt: 'Your prompt',
  experimental_telemetry: {
    isEnabled: true,
    functionId: 'my-function',
    metadata: {
      userId: '123',
      sessionId: 'abc',
    },
  },
});
```

## Common Model Names

### OpenAI
- `gpt-4` - Most capable
- `gpt-4-turbo` - Faster, cheaper
- `gpt-3.5-turbo` - Fast, economical
- `gpt-4-vision-preview` - Vision support

### Anthropic
- `claude-3-5-sonnet-20241022` - Latest, balanced
- `claude-3-opus-20240229` - Most capable
- `claude-3-sonnet-20240229` - Balanced
- `claude-3-haiku-20240307` - Fast, economical

### Google
- `gemini-1.5-pro` - Most capable
- `gemini-1.5-flash` - Fast, economical
- `gemini-2.0-flash-exp` - Latest experimental

### Groq
- `mixtral-8x7b-32768` - Good quality, fast
- `llama-3-70b-8192` - High quality
- `llama-3-8b-8192` - Fast, economical

## Response Formats

### toDataStreamResponse()
```typescript
// In API route
return result.toDataStreamResponse();
```

### pipeDataStreamToResponse()
```typescript
// In Express/other frameworks
result.pipeDataStreamToResponse(res);
```

### toTextStreamResponse()
```typescript
// Plain text stream
return result.toTextStreamResponse();
```

## File Handling

### Upload with useChat

```typescript
const { messages, handleSubmit } = useChat();

// In your form
<input
  type="file"
  onChange={async (e) => {
    const file = e.target.files[0];
    const fileData = await file.arrayBuffer();
    handleSubmit({
      experimental_attachments: [
        {
          name: file.name,
          contentType: file.type,
          data: fileData,
        },
      ],
    });
  }}
/>
```

## Debugging

### Log Requests

```typescript
const result = await generateText({
  model: openai('gpt-4'),
  prompt: 'Your prompt',
  onFinish: ({ text, usage, finishReason }) => {
    console.log('Generation finished:', {
      text,
      usage,
      finishReason,
    });
  },
});
```

### Stream Callbacks

```typescript
const result = await streamText({
  model: openai('gpt-4'),
  prompt: 'Your prompt',
  onChunk: ({ chunk }) => {
    console.log('Chunk:', chunk);
  },
  onFinish: ({ text }) => {
    console.log('Final:', text);
  },
});
```

## Cost Optimization

### Model Selection
```typescript
// Development
const model = groq('mixtral-8x7b-32768'); // Free/cheap

// Production
const model = openai('gpt-4'); // High quality

// Cost-effective
const model = mistral('mistral-small'); // Balance
```

### Token Limits
```typescript
const { text } = await generateText({
  model: openai('gpt-4'),
  prompt: 'Your prompt',
  maxTokens: 500, // Limit output cost
});
```

### Caching
```typescript
const { text } = await generateText({
  model: openai('gpt-4'),
  prompt: 'Your prompt',
  experimental_cache: {
    enabled: true,
    ttl: 3600,
  },
});
```

## Common Gotchas

1. **Always await async functions**
   ```typescript
   // Wrong
   const text = generateText({ /* ... */ });

   // Correct
   const { text } = await generateText({ /* ... */ });
   ```

2. **Streaming requires iteration**
   ```typescript
   // Wrong - doesn't output anything
   const result = await streamText({ /* ... */ });

   // Correct
   for await (const delta of result.textStream) {
     console.log(delta);
   }
   ```

3. **Tool execute must be async**
   ```typescript
   // Wrong
   execute: ({ param }) => {
     return result;
   }

   // Correct
   execute: async ({ param }) => {
     return result;
   }
   ```

4. **Messages must have role and content**
   ```typescript
   // Wrong
   messages: ['Hello', 'World']

   // Correct
   messages: [
     { role: 'user', content: 'Hello' },
     { role: 'assistant', content: 'World' }
   ]
   ```

## Resources

- **Docs**: https://ai-sdk.dev/docs
- **API Reference**: https://ai-sdk.dev/docs/reference
- **Examples**: https://github.com/vercel/ai/tree/main/examples
- **GitHub**: https://github.com/vercel/ai
- **Discussions**: https://github.com/vercel/ai/discussions

## Version Info

- Current Version: 6.0.0-beta.93
- Node.js Required: 18+
- TypeScript: Recommended
- License: Apache-2.0
