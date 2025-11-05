# Best Practices Guide

## Table of Contents

1. [Code Organization](#code-organization)
2. [Error Handling](#error-handling)
3. [Performance Optimization](#performance-optimization)
4. [Security](#security)
5. [Cost Management](#cost-management)
6. [Testing](#testing)
7. [Monitoring & Observability](#monitoring--observability)
8. [Prompt Engineering](#prompt-engineering)
9. [Production Deployment](#production-deployment)
10. [Common Pitfalls](#common-pitfalls)

---

## Code Organization

### Separate Model Configuration

```typescript
// lib/ai-models.ts
import { openai } from '@ai-sdk/openai';
import { anthropic } from '@ai-sdk/anthropic';
import { groq } from '@ai-sdk/groq';

export const models = {
  // Production models
  prod: {
    chat: openai('gpt-4'),
    fast: openai('gpt-3.5-turbo'),
    vision: openai('gpt-4-vision-preview'),
  },
  // Development models
  dev: {
    chat: groq('mixtral-8x7b-32768'),
    fast: groq('llama-3-8b-8192'),
  },
};

// Helper to select model based on environment
export function getModel(type: 'chat' | 'fast' | 'vision') {
  const env = process.env.NODE_ENV === 'production' ? 'prod' : 'dev';
  return models[env][type] || models.prod[type];
}
```

### Reusable Tool Definitions

```typescript
// lib/ai-tools.ts
import { tool } from 'ai';
import { z } from 'zod';

export const commonTools = {
  getWeather: tool({
    description: 'Get current weather for a location',
    parameters: z.object({
      location: z.string(),
      unit: z.enum(['celsius', 'fahrenheit']).default('celsius'),
    }),
    execute: async ({ location, unit }) => {
      // Implementation
    },
  }),

  searchWeb: tool({
    description: 'Search the web',
    parameters: z.object({
      query: z.string(),
      limit: z.number().default(5),
    }),
    execute: async ({ query, limit }) => {
      // Implementation
    },
  }),
};
```

### Centralized Prompts

```typescript
// lib/prompts.ts
export const systemPrompts = {
  customerService: `You are a helpful customer service agent.
    - Be polite and professional
    - Provide accurate information
    - Escalate complex issues`,

  codeReviewer: `You are an expert code reviewer.
    - Focus on security, performance, and maintainability
    - Provide actionable feedback
    - Suggest improvements with examples`,
};

export const userPrompts = {
  summarize: (text: string) => `Summarize this text concisely: ${text}`,
  translate: (text: string, language: string) =>
    `Translate this to ${language}: ${text}`,
};
```

---

## Error Handling

### Comprehensive Error Handling

```typescript
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function safeGeneration(prompt: string) {
  try {
    const { text } = await generateText({
      model: openai('gpt-4'),
      prompt,
      maxRetries: 3,
      timeout: 30000,
    });
    return { success: true, text, error: null };
  } catch (error) {
    // Handle specific error types
    if (error.name === 'AI_APICallError') {
      console.error('API Error:', {
        statusCode: error.statusCode,
        message: error.message,
        url: error.url,
      });

      // Retry with fallback model
      if (error.statusCode === 429 || error.statusCode >= 500) {
        return fallbackGeneration(prompt);
      }
    }

    if (error.name === 'AI_InvalidPromptError') {
      console.error('Invalid prompt:', error.message);
      return { success: false, error: 'Invalid prompt format' };
    }

    // Generic error
    console.error('Unexpected error:', error);
    return { success: false, error: 'Generation failed' };
  }
}

async function fallbackGeneration(prompt: string) {
  try {
    const { text } = await generateText({
      model: openai('gpt-3.5-turbo'),
      prompt,
    });
    return { success: true, text, fallback: true };
  } catch (error) {
    return { success: false, error: 'All attempts failed' };
  }
}
```

### Graceful Degradation

```typescript
export async function generateWithFallback(prompt: string) {
  const models = [
    openai('gpt-4'),
    openai('gpt-3.5-turbo'),
    groq('mixtral-8x7b-32768'),
  ];

  for (const model of models) {
    try {
      const { text } = await generateText({ model, prompt });
      return { text, model: model.modelId };
    } catch (error) {
      console.warn(`Failed with ${model.modelId}, trying next...`);
      continue;
    }
  }

  throw new Error('All models failed');
}
```

---

## Performance Optimization

### Parallel Processing

```typescript
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

// Bad: Sequential processing
async function processSequential(items: string[]) {
  const results = [];
  for (const item of items) {
    const { text } = await generateText({
      model: openai('gpt-4'),
      prompt: item,
    });
    results.push(text);
  }
  return results;
}

// Good: Parallel processing
async function processParallel(items: string[]) {
  const promises = items.map(item =>
    generateText({
      model: openai('gpt-4'),
      prompt: item,
    })
  );
  const results = await Promise.all(promises);
  return results.map(r => r.text);
}

// Better: Controlled concurrency
async function processWithConcurrency(items: string[], concurrency = 5) {
  const results = [];
  for (let i = 0; i < items.length; i += concurrency) {
    const batch = items.slice(i, i + concurrency);
    const batchResults = await Promise.all(
      batch.map(item =>
        generateText({
          model: openai('gpt-4'),
          prompt: item,
        })
      )
    );
    results.push(...batchResults.map(r => r.text));
  }
  return results;
}
```

### Streaming for Better UX

```typescript
// Bad: Wait for complete response
export async function POST(req: Request) {
  const { messages } = await req.json();

  const { text } = await generateText({
    model: openai('gpt-4'),
    messages,
  });

  return Response.json({ text });
}

// Good: Stream response
export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = await streamText({
    model: openai('gpt-4'),
    messages,
  });

  return result.toDataStreamResponse();
}
```

### Caching Strategies

```typescript
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';
import { Redis } from '@upstash/redis';

const redis = Redis.fromEnv();

export async function cachedGeneration(prompt: string, ttl = 3600) {
  const cacheKey = `ai:${hashString(prompt)}`;

  // Check cache
  const cached = await redis.get(cacheKey);
  if (cached) {
    return { text: cached, fromCache: true };
  }

  // Generate
  const { text } = await generateText({
    model: openai('gpt-4'),
    prompt,
  });

  // Cache result
  await redis.setex(cacheKey, ttl, text);

  return { text, fromCache: false };
}
```

### Batch Operations

```typescript
// Batch embeddings
import { embedMany } from 'ai';
import { openai } from '@ai-sdk/openai';

// Bad: Individual embeds
async function embedIndividual(texts: string[]) {
  const embeddings = [];
  for (const text of texts) {
    const { embedding } = await embed({
      model: openai.embedding('text-embedding-3-small'),
      value: text,
    });
    embeddings.push(embedding);
  }
  return embeddings;
}

// Good: Batch embed
async function embedBatch(texts: string[]) {
  const { embeddings } = await embedMany({
    model: openai.embedding('text-embedding-3-small'),
    values: texts,
  });
  return embeddings;
}
```

---

## Security

### Input Validation

```typescript
import { generateText } from 'ai';
import { z } from 'zod';

const userInputSchema = z.object({
  prompt: z.string().max(1000), // Limit length
  userId: z.string().uuid(),
});

export async function POST(req: Request) {
  // Validate input
  const body = await req.json();
  const validation = userInputSchema.safeParse(body);

  if (!validation.success) {
    return Response.json(
      { error: 'Invalid input', details: validation.error },
      { status: 400 }
    );
  }

  const { prompt, userId } = validation.data;

  // Sanitize prompt
  const sanitized = sanitizeInput(prompt);

  // Generate with user context isolation
  const { text } = await generateText({
    model: openai('gpt-4'),
    system: `You are assisting user ${userId}. Do not leak information about other users.`,
    prompt: sanitized,
  });

  return Response.json({ text });
}

function sanitizeInput(input: string): string {
  // Remove potential prompt injection attempts
  return input
    .replace(/\[SYSTEM\]/gi, '')
    .replace(/\[INST\]/gi, '')
    .replace(/\<\|im_start\|\>/gi, '')
    .trim();
}
```

### API Key Security

```typescript
// Bad: Expose API keys in client
// DON'T DO THIS!
const { text } = await generateText({
  model: openai('gpt-4', {
    apiKey: 'sk-...', // NEVER in client code!
  }),
  prompt,
});

// Good: Use environment variables
// .env.local
OPENAI_API_KEY=sk-...

// API route
import { openai } from '@ai-sdk/openai';

export async function POST(req: Request) {
  // API key loaded from env automatically
  const result = await streamText({
    model: openai('gpt-4'),
    messages: await req.json(),
  });

  return result.toDataStreamResponse();
}
```

### Authentication & Authorization

```typescript
import { auth } from '@/lib/auth';
import { db } from '@/lib/db';

export async function POST(req: Request) {
  // Authenticate user
  const session = await auth(req);
  if (!session) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }

  // Check permissions
  const user = await db.users.findUnique({
    where: { id: session.userId },
  });

  if (!user.hasAIAccess) {
    return Response.json({ error: 'Forbidden' }, { status: 403 });
  }

  // Check usage limits
  const usage = await db.usage.aggregate({
    where: {
      userId: session.userId,
      createdAt: { gte: startOfMonth() },
    },
    _sum: { tokens: true },
  });

  if (usage._sum.tokens > user.tokenLimit) {
    return Response.json({ error: 'Quota exceeded' }, { status: 429 });
  }

  // Proceed with generation
  const result = await streamText({
    model: openai('gpt-4'),
    messages: await req.json(),
  });

  return result.toDataStreamResponse();
}
```

### Content Filtering

```typescript
import { generateText } from 'ai';

export async function moderatedGeneration(prompt: string) {
  // Pre-check with OpenAI moderation API
  const moderation = await fetch('https://api.openai.com/v1/moderations', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({ input: prompt }),
  });

  const moderationResult = await moderation.json();

  if (moderationResult.results[0].flagged) {
    throw new Error('Content violates policy');
  }

  // Proceed with generation
  const { text } = await generateText({
    model: openai('gpt-4'),
    prompt,
  });

  return text;
}
```

---

## Cost Management

### Usage Tracking

```typescript
import { generateText } from 'ai';
import { db } from '@/lib/db';

export async function trackedGeneration(
  prompt: string,
  userId: string
) {
  const startTime = Date.now();

  const { text, usage } = await generateText({
    model: openai('gpt-4'),
    prompt,
  });

  const duration = Date.now() - startTime;

  // Calculate cost (example rates)
  const cost = (
    (usage.promptTokens * 0.03 / 1000) +
    (usage.completionTokens * 0.06 / 1000)
  );

  // Log usage
  await db.usage.create({
    data: {
      userId,
      model: 'gpt-4',
      promptTokens: usage.promptTokens,
      completionTokens: usage.completionTokens,
      totalTokens: usage.totalTokens,
      cost,
      duration,
      timestamp: new Date(),
    },
  });

  return text;
}
```

### Rate Limiting

```typescript
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '1 m'), // 10 requests per minute
});

export async function POST(req: Request) {
  const { userId } = await auth(req);

  // Check rate limit
  const { success, limit, remaining, reset } = await ratelimit.limit(userId);

  if (!success) {
    return Response.json(
      {
        error: 'Rate limit exceeded',
        limit,
        remaining,
        reset: new Date(reset),
      },
      {
        status: 429,
        headers: {
          'X-RateLimit-Limit': limit.toString(),
          'X-RateLimit-Remaining': remaining.toString(),
          'X-RateLimit-Reset': reset.toString(),
        },
      }
    );
  }

  // Proceed with generation
  const result = await streamText({ /* ... */ });
  return result.toDataStreamResponse();
}
```

### Model Selection by Task

```typescript
function selectModel(task: {
  complexity: 'simple' | 'medium' | 'complex';
  latency: 'low' | 'high';
  budget: 'strict' | 'flexible';
}) {
  if (task.budget === 'strict') {
    return groq('llama-3-8b-8192');
  }

  if (task.complexity === 'simple' && task.latency === 'low') {
    return openai('gpt-3.5-turbo');
  }

  if (task.complexity === 'complex') {
    return openai('gpt-4');
  }

  return mistral('mistral-medium');
}
```

---

## Testing

### Unit Tests

```typescript
import { describe, it, expect, vi } from 'vitest';
import { generateText } from 'ai';

describe('AI Generation', () => {
  it('should generate text successfully', async () => {
    const { text } = await generateText({
      model: openai('gpt-4'),
      prompt: 'Say hello',
    });

    expect(text).toBeTruthy();
    expect(typeof text).toBe('string');
  });

  it('should handle errors gracefully', async () => {
    await expect(
      generateText({
        model: openai('invalid-model'),
        prompt: 'test',
      })
    ).rejects.toThrow();
  });
});
```

### Mocking for Tests

```typescript
import { generateText } from 'ai';
import { createMockModel } from 'ai/test';

const mockModel = createMockModel({
  modelId: 'mock-model',
  defaultResponse: {
    text: 'Mocked response',
  },
});

describe('With mock', () => {
  it('should use mocked model', async () => {
    const { text } = await generateText({
      model: mockModel,
      prompt: 'test',
    });

    expect(text).toBe('Mocked response');
  });
});
```

### Integration Tests

```typescript
import { describe, it, expect } from 'vitest';

describe('Chat API', () => {
  it('should stream responses', async () => {
    const response = await fetch('http://localhost:3000/api/chat', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        messages: [{ role: 'user', content: 'Hello' }],
      }),
    });

    expect(response.ok).toBe(true);
    expect(response.headers.get('content-type')).toContain('text/plain');

    const reader = response.body.getReader();
    const { value } = await reader.read();
    expect(value).toBeTruthy();
  });
});
```

---

## Monitoring & Observability

### OpenTelemetry Integration

```typescript
import { trace } from '@opentelemetry/api';
import { generateText } from 'ai';

export async function instrumentedGeneration(prompt: string) {
  const tracer = trace.getTracer('ai-service');

  return tracer.startActiveSpan('generateText', async (span) => {
    try {
      const { text, usage } = await generateText({
        model: openai('gpt-4'),
        prompt,
        experimental_telemetry: {
          isEnabled: true,
          functionId: 'generateText',
          metadata: {
            prompt: prompt.substring(0, 100),
          },
        },
      });

      span.setAttributes({
        'ai.model': 'gpt-4',
        'ai.tokens.prompt': usage.promptTokens,
        'ai.tokens.completion': usage.completionTokens,
        'ai.tokens.total': usage.totalTokens,
      });

      span.end();
      return text;
    } catch (error) {
      span.recordException(error);
      span.setStatus({ code: 2 }); // ERROR
      span.end();
      throw error;
    }
  });
}
```

### Logging Best Practices

```typescript
import { generateText } from 'ai';
import { logger } from '@/lib/logger';

export async function loggedGeneration(prompt: string, userId: string) {
  const requestId = generateId();

  logger.info('AI generation started', {
    requestId,
    userId,
    promptLength: prompt.length,
    model: 'gpt-4',
  });

  try {
    const startTime = Date.now();

    const { text, usage } = await generateText({
      model: openai('gpt-4'),
      prompt,
    });

    const duration = Date.now() - startTime;

    logger.info('AI generation completed', {
      requestId,
      userId,
      duration,
      usage,
      outputLength: text.length,
    });

    return text;
  } catch (error) {
    logger.error('AI generation failed', {
      requestId,
      userId,
      error: error.message,
      stack: error.stack,
    });
    throw error;
  }
}
```

---

## Prompt Engineering

### Clear Instructions

```typescript
// Bad: Vague prompt
const bad = await generateText({
  model: openai('gpt-4'),
  prompt: 'Write about AI',
});

// Good: Specific instructions
const good = await generateText({
  model: openai('gpt-4'),
  prompt: `Write a 300-word technical article about AI in healthcare.

  Include:
  - Current applications
  - Benefits and challenges
  - Future outlook

  Tone: Professional, accessible to non-experts
  Format: Structured with clear sections`,
});
```

### Few-Shot Learning

```typescript
const { text } = await generateText({
  model: openai('gpt-4'),
  prompt: `Extract key information from job postings.

  Example 1:
  Input: "Software Engineer at TechCo. Remote. $120k-150k. Python, React."
  Output: {"title": "Software Engineer", "company": "TechCo", "location": "Remote", "salary": "$120k-150k", "skills": ["Python", "React"]}

  Example 2:
  Input: "Marketing Manager needed in NYC. Full-time. Experience required."
  Output: {"title": "Marketing Manager", "company": "Unknown", "location": "NYC", "salary": "Not specified", "skills": []}

  Now extract from this posting:
  "${jobPosting}"`,
});
```

### Structured Prompts

```typescript
const systemPrompt = `You are a professional email writer.

Guidelines:
1. Match the specified tone (formal/casual/friendly)
2. Keep emails concise (under 200 words)
3. Use clear subject lines
4. Include proper greetings and closings
5. Focus on the main purpose

Format your response as JSON with:
- subject: string
- body: string
- tone: string`;

const { object } = await generateObject({
  model: openai('gpt-4'),
  schema: emailSchema,
  system: systemPrompt,
  prompt: userRequest,
});
```

---

## Production Deployment

### Environment Configuration

```typescript
// config/ai.ts
export const aiConfig = {
  models: {
    chat: process.env.AI_CHAT_MODEL || 'gpt-4',
    fast: process.env.AI_FAST_MODEL || 'gpt-3.5-turbo',
    vision: process.env.AI_VISION_MODEL || 'gpt-4-vision-preview',
  },
  limits: {
    maxTokens: parseInt(process.env.AI_MAX_TOKENS || '1000'),
    requestsPerMinute: parseInt(process.env.AI_RATE_LIMIT || '10'),
    maxRetries: parseInt(process.env.AI_MAX_RETRIES || '3'),
  },
  features: {
    caching: process.env.AI_CACHING_ENABLED === 'true',
    telemetry: process.env.AI_TELEMETRY_ENABLED === 'true',
  },
};
```

### Health Checks

```typescript
// app/api/health/route.ts
export async function GET() {
  try {
    // Quick generation test
    const { text } = await generateText({
      model: openai('gpt-3.5-turbo'),
      prompt: 'test',
      maxTokens: 5,
    });

    return Response.json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
      aiServiceUp: true,
    });
  } catch (error) {
    return Response.json(
      {
        status: 'unhealthy',
        error: error.message,
        aiServiceUp: false,
      },
      { status: 503 }
    );
  }
}
```

### Graceful Shutdown

```typescript
let isShuttingDown = false;

process.on('SIGTERM', () => {
  console.log('SIGTERM received, starting graceful shutdown');
  isShuttingDown = true;

  // Stop accepting new requests
  server.close(() => {
    console.log('Server closed');
    process.exit(0);
  });

  // Force exit after timeout
  setTimeout(() => {
    console.error('Forced shutdown');
    process.exit(1);
  }, 30000);
});

export async function POST(req: Request) {
  if (isShuttingDown) {
    return Response.json(
      { error: 'Server is shutting down' },
      { status: 503 }
    );
  }

  // Handle request
}
```

---

## Common Pitfalls

### 1. Not Handling Streaming Properly

```typescript
// Wrong: Not consuming stream
const result = await streamText({ model, prompt });
return Response.json({ done: true }); // Stream never consumed!

// Correct: Consume or return stream
const result = await streamText({ model, prompt });
return result.toDataStreamResponse();
```

### 2. Forgetting Async/Await

```typescript
// Wrong
const text = generateText({ model, prompt }); // Returns Promise!

// Correct
const { text } = await generateText({ model, prompt });
```

### 3. Not Validating Tool Parameters

```typescript
// Wrong: No validation
const tool = tool({
  parameters: z.object({ email: z.string() }), // Accepts any string!
  execute: async ({ email }) => sendEmail(email),
});

// Correct: Proper validation
const tool = tool({
  parameters: z.object({
    email: z.string().email(), // Validates email format
  }),
  execute: async ({ email }) => sendEmail(email),
});
```

### 4. Exposing Sensitive Data in Prompts

```typescript
// Wrong: Exposing sensitive data
const { text } = await generateText({
  model: openai('gpt-4'),
  prompt: `User password: ${password}`, // Never do this!
});

// Correct: Keep sensitive data separate
const { text } = await generateText({
  model: openai('gpt-4'),
  prompt: 'Generate password reset instructions',
});
```

### 5. Not Setting Token Limits

```typescript
// Wrong: No limit (costly!)
const { text } = await generateText({
  model: openai('gpt-4'),
  prompt: longPrompt,
});

// Correct: Set appropriate limits
const { text } = await generateText({
  model: openai('gpt-4'),
  prompt: longPrompt,
  maxTokens: 500, // Control costs
});
```

---

## Checklist for Production

- [ ] API keys stored in environment variables
- [ ] Input validation and sanitization
- [ ] Rate limiting implemented
- [ ] Error handling and logging
- [ ] Usage tracking and cost monitoring
- [ ] Caching for repeated requests
- [ ] Authentication and authorization
- [ ] Health check endpoints
- [ ] Monitoring and alerting
- [ ] Testing (unit and integration)
- [ ] Documentation
- [ ] Graceful shutdown handling
- [ ] Token limits configured
- [ ] Streaming properly handled
- [ ] Fallback models configured

---

Following these best practices will help you build robust, secure, and cost-effective AI applications with the Vercel AI SDK.
