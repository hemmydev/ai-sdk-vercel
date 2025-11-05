# Comprehensive Use Cases Guide

This guide provides detailed implementation examples for common AI SDK use cases.

## Table of Contents

1. [Chatbots & Conversational AI](#1-chatbots--conversational-ai)
2. [Code Generation & Analysis](#2-code-generation--analysis)
3. [Content Creation](#3-content-creation)
4. [Data Extraction & Processing](#4-data-extraction--processing)
5. [Semantic Search & RAG](#5-semantic-search--rag)
6. [Autonomous Agents](#6-autonomous-agents)
7. [Multimodal Applications](#7-multimodal-applications)
8. [Voice Interfaces](#8-voice-interfaces)
9. [Document Analysis](#9-document-analysis)
10. [Real-time Streaming Apps](#10-real-time-streaming-apps)

---

## 1. Chatbots & Conversational AI

### Basic Chat Application

**Stack**: Next.js + React + OpenAI

```typescript
// app/api/chat/route.ts
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = await streamText({
    model: openai('gpt-4'),
    system: 'You are a helpful assistant.',
    messages,
  });

  return result.toDataStreamResponse();
}

// app/page.tsx
'use client';

import { useChat } from '@ai-sdk/react';

export default function ChatPage() {
  const { messages, input, handleInputChange, handleSubmit, isLoading } = useChat();

  return (
    <div className="flex flex-col h-screen">
      <div className="flex-1 overflow-y-auto p-4">
        {messages.map(message => (
          <div key={message.id} className={`mb-4 ${message.role === 'user' ? 'text-right' : 'text-left'}`}>
            <div className={`inline-block p-3 rounded-lg ${
              message.role === 'user' ? 'bg-blue-500 text-white' : 'bg-gray-200'
            }`}>
              {message.content}
            </div>
          </div>
        ))}
      </div>

      <form onSubmit={handleSubmit} className="p-4 border-t">
        <input
          value={input}
          onChange={handleInputChange}
          placeholder="Type your message..."
          disabled={isLoading}
          className="w-full p-2 border rounded"
        />
      </form>
    </div>
  );
}
```

### Chat with Memory & Context

```typescript
// Using conversation history with system context
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';
import { db } from '@/lib/db'; // Your database

export async function POST(req: Request) {
  const { messages, userId } = await req.json();

  // Load user context
  const userProfile = await db.users.findUnique({ where: { id: userId } });
  const recentHistory = await db.conversations.findMany({
    where: { userId },
    orderBy: { createdAt: 'desc' },
    take: 5,
  });

  const result = await streamText({
    model: openai('gpt-4'),
    system: `You are a helpful assistant for ${userProfile.name}.
      Recent conversation context: ${recentHistory.map(h => h.summary).join('\n')}
      User preferences: ${userProfile.preferences}`,
    messages,
  });

  // Save conversation
  await db.conversations.create({
    data: {
      userId,
      messages: JSON.stringify(messages),
    },
  });

  return result.toDataStreamResponse();
}
```

### Multi-language Support Bot

```typescript
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function POST(req: Request) {
  const { messages, language = 'en' } = await req.json();

  const systemPrompts = {
    en: 'You are a helpful customer support assistant.',
    es: 'Eres un asistente útil de atención al cliente.',
    fr: 'Vous êtes un assistant de support client utile.',
    de: 'Sie sind ein hilfreicher Kundensupport-Assistent.',
  };

  const result = await streamText({
    model: openai('gpt-4'),
    system: systemPrompts[language] || systemPrompts.en,
    messages,
  });

  return result.toDataStreamResponse();
}
```

### Chatbot with Tool Calling

```typescript
import { streamText, tool } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = await streamText({
    model: openai('gpt-4'),
    messages,
    tools: {
      getWeather: tool({
        description: 'Get current weather for a location',
        parameters: z.object({
          location: z.string().describe('City name'),
          unit: z.enum(['celsius', 'fahrenheit']).default('celsius'),
        }),
        execute: async ({ location, unit }) => {
          const response = await fetch(
            `https://api.weatherapi.com/v1/current.json?key=${process.env.WEATHER_API_KEY}&q=${location}`
          );
          const data = await response.json();
          return {
            temperature: unit === 'celsius' ? data.current.temp_c : data.current.temp_f,
            condition: data.current.condition.text,
            location: data.location.name,
          };
        },
      }),

      searchProducts: tool({
        description: 'Search for products in the catalog',
        parameters: z.object({
          query: z.string(),
          category: z.string().optional(),
        }),
        execute: async ({ query, category }) => {
          const products = await db.products.findMany({
            where: {
              name: { contains: query },
              ...(category && { category }),
            },
            take: 5,
          });
          return products;
        },
      }),

      bookAppointment: tool({
        description: 'Book an appointment',
        parameters: z.object({
          date: z.string(),
          time: z.string(),
          service: z.string(),
        }),
        execute: async ({ date, time, service }) => {
          const appointment = await db.appointments.create({
            data: { date, time, service },
          });
          return { appointmentId: appointment.id, confirmed: true };
        },
      }),
    },
  });

  return result.toDataStreamResponse();
}
```

---

## 2. Code Generation & Analysis

### Code Generator

```typescript
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const codeSchema = z.object({
  language: z.string(),
  code: z.string(),
  explanation: z.string(),
  tests: z.array(z.string()),
  dependencies: z.array(z.object({
    name: z.string(),
    version: z.string(),
  })),
  documentation: z.string(),
});

export async function generateCode(prompt: string) {
  const { object } = await generateObject({
    model: openai('gpt-4'),
    schema: codeSchema,
    prompt: `Generate production-ready code for: ${prompt}

    Include:
    - Clean, well-commented code
    - Comprehensive tests
    - Dependencies with versions
    - Documentation with usage examples`,
  });

  return object;
}

// Usage
const result = await generateCode('REST API endpoint for user authentication with JWT');
console.log(result.code);
console.log(result.tests);
```

### Code Review Agent

```typescript
import { generateText } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';

export async function reviewCode(code: string, language: string) {
  const { text } = await generateText({
    model: anthropic('claude-3-5-sonnet-20241022'),
    prompt: `Review this ${language} code and provide:
    1. Security vulnerabilities
    2. Performance issues
    3. Code quality improvements
    4. Best practice violations
    5. Suggested refactoring

    Code:
    \`\`\`${language}
    ${code}
    \`\`\``,
    maxTokens: 2000,
  });

  return text;
}
```

### Documentation Generator

```typescript
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function generateDocs(codebase: string) {
  const result = await streamText({
    model: openai('gpt-4'),
    prompt: `Generate comprehensive documentation for this codebase:

    ${codebase}

    Include:
    - Overview and architecture
    - API reference
    - Usage examples
    - Setup instructions
    - Contributing guidelines`,
  });

  return result.toDataStreamResponse();
}
```

### Bug Fixer

```typescript
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export async function fixBug(code: string, error: string) {
  const { object } = await generateObject({
    model: openai('gpt-4'),
    schema: z.object({
      diagnosis: z.string(),
      fixedCode: z.string(),
      explanation: z.string(),
      preventionTips: z.array(z.string()),
    }),
    prompt: `Fix this bug:

    Code:
    ${code}

    Error:
    ${error}`,
  });

  return object;
}
```

---

## 3. Content Creation

### Blog Post Generator

```typescript
import { generateObject } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';
import { z } from 'zod';

const blogPostSchema = z.object({
  title: z.string(),
  subtitle: z.string(),
  introduction: z.string(),
  sections: z.array(z.object({
    heading: z.string(),
    content: z.string(),
  })),
  conclusion: z.string(),
  tags: z.array(z.string()),
  metaDescription: z.string(),
  estimatedReadTime: z.number(),
});

export async function generateBlogPost(topic: string, tone: string) {
  const { object } = await generateObject({
    model: anthropic('claude-3-5-sonnet-20241022'),
    schema: blogPostSchema,
    prompt: `Write a comprehensive blog post about: ${topic}

    Tone: ${tone}
    Target audience: Technical professionals
    Length: 1500-2000 words

    Make it engaging, informative, and SEO-optimized.`,
  });

  return object;
}
```

### Social Media Content Generator

```typescript
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export async function generateSocialContent(topic: string) {
  const { object } = await generateObject({
    model: openai('gpt-4'),
    schema: z.object({
      tweet: z.string().max(280),
      linkedInPost: z.string(),
      instagramCaption: z.string(),
      hashtags: z.array(z.string()),
      imagePrompt: z.string(),
    }),
    prompt: `Create social media content for: ${topic}

    Generate platform-specific content optimized for engagement.`,
  });

  return object;
}
```

### Email Writer

```typescript
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function writeEmail(context: {
  recipient: string;
  purpose: string;
  tone: 'formal' | 'casual' | 'friendly';
  keyPoints: string[];
}) {
  const { text } = await generateText({
    model: openai('gpt-4'),
    prompt: `Write a ${context.tone} email to ${context.recipient}.

    Purpose: ${context.purpose}

    Key points to include:
    ${context.keyPoints.map((p, i) => `${i + 1}. ${p}`).join('\n')}

    Make it clear, concise, and professional.`,
  });

  return text;
}
```

### Product Description Generator

```typescript
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export async function generateProductDescription(product: {
  name: string;
  features: string[];
  category: string;
  targetAudience: string;
}) {
  const { object } = await generateObject({
    model: openai('gpt-4'),
    schema: z.object({
      shortDescription: z.string().max(160),
      longDescription: z.string(),
      bulletPoints: z.array(z.string()),
      seoKeywords: z.array(z.string()),
      callToAction: z.string(),
    }),
    prompt: `Generate compelling product descriptions for:

    Product: ${product.name}
    Category: ${product.category}
    Target Audience: ${product.targetAudience}
    Features: ${product.features.join(', ')}`,
  });

  return object;
}
```

---

## 4. Data Extraction & Processing

### Extract Structured Data from Text

```typescript
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export async function extractContacts(text: string) {
  const { object } = await generateObject({
    model: openai('gpt-4'),
    schema: z.object({
      contacts: z.array(z.object({
        name: z.string(),
        email: z.string().email().optional(),
        phone: z.string().optional(),
        company: z.string().optional(),
        title: z.string().optional(),
      })),
    }),
    prompt: `Extract all contact information from this text: ${text}`,
  });

  return object.contacts;
}
```

### Invoice Parser

```typescript
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export async function parseInvoice(invoiceText: string) {
  const { object } = await generateObject({
    model: openai('gpt-4-vision'),
    schema: z.object({
      invoiceNumber: z.string(),
      date: z.string(),
      dueDate: z.string(),
      vendor: z.object({
        name: z.string(),
        address: z.string(),
        contact: z.string().optional(),
      }),
      customer: z.object({
        name: z.string(),
        address: z.string(),
      }),
      items: z.array(z.object({
        description: z.string(),
        quantity: z.number(),
        unitPrice: z.number(),
        total: z.number(),
      })),
      subtotal: z.number(),
      tax: z.number(),
      total: z.number(),
    }),
    prompt: `Extract all information from this invoice: ${invoiceText}`,
  });

  return object;
}
```

### Resume Parser

```typescript
import { generateObject } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';
import { z } from 'zod';

export async function parseResume(resumeText: string) {
  const { object } = await generateObject({
    model: anthropic('claude-3-5-sonnet-20241022'),
    schema: z.object({
      personalInfo: z.object({
        name: z.string(),
        email: z.string(),
        phone: z.string().optional(),
        location: z.string().optional(),
        linkedin: z.string().optional(),
      }),
      summary: z.string(),
      experience: z.array(z.object({
        company: z.string(),
        title: z.string(),
        startDate: z.string(),
        endDate: z.string().optional(),
        description: z.string(),
        achievements: z.array(z.string()),
      })),
      education: z.array(z.object({
        institution: z.string(),
        degree: z.string(),
        field: z.string(),
        graduationDate: z.string(),
      })),
      skills: z.array(z.string()),
    }),
    prompt: `Parse this resume and extract all information: ${resumeText}`,
  });

  return object;
}
```

### Sentiment Analysis

```typescript
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export async function analyzeSentiment(texts: string[]) {
  const { object } = await generateObject({
    model: openai('gpt-4'),
    schema: z.object({
      analyses: z.array(z.object({
        text: z.string(),
        sentiment: z.enum(['positive', 'negative', 'neutral']),
        score: z.number().min(-1).max(1),
        emotions: z.array(z.string()),
        topics: z.array(z.string()),
      })),
      overallSentiment: z.enum(['positive', 'negative', 'neutral']),
    }),
    prompt: `Analyze the sentiment of these texts:
    ${texts.map((t, i) => `${i + 1}. ${t}`).join('\n')}`,
  });

  return object;
}
```

---

## 5. Semantic Search & RAG

### Complete RAG System

```typescript
import { embed, embedMany, generateText } from 'ai';
import { openai } from '@ai-sdk/openai';
import { vectorDB } from '@/lib/vector-db'; // Your vector database

// 1. Index documents
export async function indexDocuments(documents: Array<{ id: string; content: string }>) {
  const { embeddings } = await embedMany({
    model: openai.embedding('text-embedding-3-small'),
    values: documents.map(d => d.content),
  });

  await vectorDB.upsert(
    documents.map((doc, i) => ({
      id: doc.id,
      embedding: embeddings[i],
      metadata: { content: doc.content },
    }))
  );
}

// 2. Search with RAG
export async function searchWithRAG(query: string) {
  // Get query embedding
  const { embedding: queryEmbedding } = await embed({
    model: openai.embedding('text-embedding-3-small'),
    value: query,
  });

  // Search vector database
  const results = await vectorDB.search(queryEmbedding, { limit: 5 });

  // Generate response with context
  const context = results.map(r => r.metadata.content).join('\n\n');

  const { text } = await generateText({
    model: openai('gpt-4'),
    system: `Answer the question based on this context. If the context doesn't contain the answer, say so.

    Context:
    ${context}`,
    prompt: query,
  });

  return {
    answer: text,
    sources: results.map(r => ({ id: r.id, score: r.score })),
  };
}
```

### Semantic Search Engine

```typescript
import { embed } from 'ai';
import { cohere } from '@ai-sdk/cohere';

export async function semanticSearch(
  query: string,
  documents: Array<{ id: string; content: string }>
) {
  // Get embeddings
  const { embedding: queryEmbedding } = await embed({
    model: cohere.embedding('embed-english-v3.0'),
    value: query,
  });

  // Calculate similarity scores
  const results = documents.map(doc => ({
    ...doc,
    score: cosineSimilarity(queryEmbedding, doc.embedding),
  }));

  // Sort by relevance
  results.sort((a, b) => b.score - a.score);

  // Rerank top results with Cohere
  const topResults = results.slice(0, 20);
  const reranked = await rerank({
    model: cohere.reranker('rerank-english-v3.0'),
    query,
    documents: topResults.map(r => r.content),
  });

  return reranked;
}
```

### Conversational RAG

```typescript
import { streamText, tool } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export async function conversationalRAG(messages: Array<Message>) {
  const result = await streamText({
    model: openai('gpt-4'),
    messages,
    tools: {
      searchKnowledgeBase: tool({
        description: 'Search the knowledge base for relevant information',
        parameters: z.object({
          query: z.string(),
        }),
        execute: async ({ query }) => {
          const results = await searchWithRAG(query);
          return results;
        },
      }),
    },
  });

  return result.toDataStreamResponse();
}
```

---

## 6. Autonomous Agents

### Research Agent

```typescript
import { ToolLoopAgent, tool } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const researchAgent = new ToolLoopAgent({
  model: openai('gpt-4'),
  system: 'You are a research assistant. Conduct thorough research and provide comprehensive reports.',
  tools: {
    webSearch: tool({
      description: 'Search the web for information',
      parameters: z.object({
        query: z.string(),
      }),
      execute: async ({ query }) => {
        const response = await fetch(
          `https://api.tavily.com/search?query=${encodeURIComponent(query)}`,
          {
            headers: { 'Authorization': `Bearer ${process.env.TAVILY_API_KEY}` }
          }
        );
        return await response.json();
      },
    }),

    readWebpage: tool({
      description: 'Read content from a specific webpage',
      parameters: z.object({
        url: z.string().url(),
      }),
      execute: async ({ url }) => {
        const response = await fetch(url);
        const html = await response.text();
        // Extract text content
        const text = extractText(html);
        return text;
      },
    }),

    saveFindings: tool({
      description: 'Save research findings to a file',
      parameters: z.object({
        title: z.string(),
        content: z.string(),
      }),
      execute: async ({ title, content }) => {
        await fs.writeFile(`research/${title}.md`, content);
        return { saved: true };
      },
    }),
  },
  maxSteps: 15,
});

// Usage
const result = await researchAgent.generate({
  messages: [{
    role: 'user',
    content: 'Research the latest developments in quantum computing and create a comprehensive report.',
  }],
});
```

### Customer Service Agent

```typescript
import { ToolLoopAgent, tool } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';
import { z } from 'zod';

const customerServiceAgent = new ToolLoopAgent({
  model: anthropic('claude-3-5-sonnet-20241022'),
  system: `You are a customer service agent. Help customers with:
  - Order tracking
  - Returns and refunds
  - Product questions
  - Account issues

  Be empathetic, helpful, and professional.`,
  tools: {
    lookupOrder: tool({
      description: 'Look up order details',
      parameters: z.object({
        orderId: z.string(),
      }),
      execute: async ({ orderId }) => {
        const order = await db.orders.findUnique({
          where: { id: orderId },
          include: { items: true },
        });
        return order;
      },
    }),

    initiateReturn: tool({
      description: 'Initiate a return for an order',
      parameters: z.object({
        orderId: z.string(),
        reason: z.string(),
      }),
      execute: async ({ orderId, reason }) => {
        const returnRequest = await db.returns.create({
          data: { orderId, reason, status: 'pending' },
        });
        return { returnId: returnRequest.id, status: 'initiated' };
      },
    }),

    checkInventory: tool({
      description: 'Check product inventory',
      parameters: z.object({
        productId: z.string(),
      }),
      execute: async ({ productId }) => {
        const product = await db.products.findUnique({
          where: { id: productId },
          select: { name: true, stock: true, price: true },
        });
        return product;
      },
    }),

    escalateToHuman: tool({
      description: 'Escalate issue to human agent',
      parameters: z.object({
        reason: z.string(),
        priority: z.enum(['low', 'medium', 'high']),
      }),
      execute: async ({ reason, priority }) => {
        await notifyHumanAgent({ reason, priority });
        return { escalated: true, ticketId: generateTicketId() };
      },
    }),
  },
});
```

### Code Execution Agent

```typescript
import { ToolLoopAgent, tool } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';
import { execSync } from 'child_process';

const codeAgent = new ToolLoopAgent({
  model: openai('gpt-4'),
  system: 'You are a coding assistant with access to a sandboxed environment.',
  tools: {
    writeCode: tool({
      description: 'Write code to a file',
      parameters: z.object({
        filename: z.string(),
        code: z.string(),
      }),
      execute: async ({ filename, code }) => {
        await fs.writeFile(`/sandbox/${filename}`, code);
        return { written: true };
      },
    }),

    executeCode: tool({
      description: 'Execute code in sandbox',
      parameters: z.object({
        command: z.string(),
      }),
      execute: async ({ command }) => {
        try {
          const output = execSync(command, {
            cwd: '/sandbox',
            timeout: 5000,
          }).toString();
          return { output, error: null };
        } catch (error) {
          return { output: null, error: error.message };
        }
      },
    }),

    runTests: tool({
      description: 'Run test suite',
      parameters: z.object({
        testFile: z.string(),
      }),
      execute: async ({ testFile }) => {
        const output = execSync(`npm test ${testFile}`, {
          cwd: '/sandbox',
        }).toString();
        return { results: output };
      },
    }),
  },
});
```

---

## 7. Multimodal Applications

### Image Analysis App

```typescript
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function analyzeImage(imageUrl: string, question?: string) {
  const { text } = await generateText({
    model: openai('gpt-4-vision-preview'),
    messages: [{
      role: 'user',
      content: [
        {
          type: 'text',
          text: question || 'Describe this image in detail, including objects, people, colors, and setting.'
        },
        { type: 'image', image: imageUrl },
      ],
    }],
  });

  return text;
}

// Usage examples
await analyzeImage(imageUrl, 'What products are visible in this image?');
await analyzeImage(imageUrl, 'Is there any text in this image? If so, transcribe it.');
await analyzeImage(imageUrl, 'Describe the mood and atmosphere of this scene.');
```

### AI Image Generator with Iterative Refinement

```typescript
import { generateImage } from 'ai';
import { luma } from '@ai-sdk/luma';
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function generateAndRefineImage(userPrompt: string) {
  // 1. Enhance prompt with AI
  const { text: enhancedPrompt } = await generateText({
    model: openai('gpt-4'),
    prompt: `Enhance this image generation prompt to be more detailed and effective:
    "${userPrompt}"

    Add artistic style, lighting, composition details, and quality descriptors.`,
  });

  // 2. Generate image
  const { image } = await generateImage({
    model: luma.image('photon-1'),
    prompt: enhancedPrompt,
    size: '1024x1024',
  });

  return {
    image,
    enhancedPrompt,
  };
}
```

### Video Understanding

```typescript
import { generateText } from 'ai';
import { google } from '@ai-sdk/google';

export async function analyzeVideo(videoUrl: string) {
  const { text } = await generateText({
    model: google('gemini-1.5-pro'),
    messages: [{
      role: 'user',
      content: [
        { type: 'text', text: 'Analyze this video and provide a detailed summary, key moments, and transcript.' },
        { type: 'video', video: videoUrl },
      ],
    }],
  });

  return text;
}
```

---

## 8. Voice Interfaces

### Complete Voice Assistant

```typescript
import { transcribe, generateText, generateSpeech } from 'ai';
import { deepgram } from '@ai-sdk/deepgram';
import { openai } from '@ai-sdk/openai';
import { elevenlabs } from '@ai-sdk/elevenlabs';

export async function processVoiceCommand(audioBuffer: Buffer) {
  // 1. Speech to text
  const { text: userInput } = await transcribe({
    model: deepgram.transcription('nova-3'),
    audio: audioBuffer,
  });

  // 2. Process with LLM
  const { text: responseText } = await generateText({
    model: openai('gpt-4'),
    system: 'You are a helpful voice assistant. Keep responses concise and natural for speech.',
    prompt: userInput,
  });

  // 3. Text to speech
  const { audio: responseAudio } = await generateSpeech({
    model: elevenlabs.textToSpeech('eleven_multilingual_v2'),
    text: responseText,
    voice: 'nova',
  });

  return {
    transcript: userInput,
    responseText,
    responseAudio,
  };
}
```

### Real-time Voice Chat

```typescript
import { WebSocket } from 'ws';
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

export function setupVoiceChat(ws: WebSocket) {
  let conversationHistory = [];

  ws.on('message', async (audioChunk) => {
    // 1. Transcribe streaming audio
    const { text } = await transcribe({
      model: deepgram.transcription('nova-3'),
      audio: audioChunk,
      streaming: true,
    });

    if (!text) return;

    // 2. Generate response
    conversationHistory.push({ role: 'user', content: text });

    const result = await streamText({
      model: openai('gpt-4'),
      messages: conversationHistory,
    });

    // 3. Stream response as speech
    for await (const delta of result.textStream) {
      const { audio } = await generateSpeech({
        model: elevenlabs.textToSpeech('eleven_turbo_v2'),
        text: delta,
      });

      ws.send(audio);
    }

    conversationHistory.push({ role: 'assistant', content: result.text });
  });
}
```

---

## 9. Document Analysis

### PDF Analyzer

```typescript
import { generateObject } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';
import { z } from 'zod';
import pdf from 'pdf-parse';

export async function analyzePDF(pdfBuffer: Buffer) {
  // Extract text from PDF
  const pdfData = await pdf(pdfBuffer);

  // Analyze with Claude (large context window)
  const { object } = await generateObject({
    model: anthropic('claude-3-5-sonnet-20241022'),
    schema: z.object({
      summary: z.string(),
      keyPoints: z.array(z.string()),
      entities: z.object({
        people: z.array(z.string()),
        organizations: z.array(z.string()),
        dates: z.array(z.string()),
        locations: z.array(z.string()),
      }),
      topics: z.array(z.string()),
      sentiment: z.enum(['positive', 'negative', 'neutral']),
      actionItems: z.array(z.string()),
    }),
    prompt: `Analyze this document comprehensively:

    ${pdfData.text}`,
  });

  return object;
}
```

### Contract Review

```typescript
import { generateObject } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';
import { z } from 'zod';

export async function reviewContract(contractText: string) {
  const { object } = await generateObject({
    model: anthropic('claude-3-5-sonnet-20241022'),
    schema: z.object({
      contractType: z.string(),
      parties: z.array(z.object({
        name: z.string(),
        role: z.string(),
      })),
      keyTerms: z.array(z.object({
        term: z.string(),
        definition: z.string(),
        importance: z.enum(['critical', 'important', 'standard']),
      })),
      obligations: z.array(z.object({
        party: z.string(),
        obligation: z.string(),
        deadline: z.string().optional(),
      })),
      risks: z.array(z.object({
        risk: z.string(),
        severity: z.enum(['high', 'medium', 'low']),
        mitigation: z.string(),
      })),
      recommendations: z.array(z.string()),
      summary: z.string(),
    }),
    prompt: `Review this contract and identify key terms, obligations, and risks:

    ${contractText}`,
  });

  return object;
}
```

---

## 10. Real-time Streaming Apps

### Live News Aggregator

```typescript
import { streamText, tool } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export async function streamNewsAnalysis(topic: string) {
  const result = await streamText({
    model: openai('gpt-4'),
    prompt: `Provide real-time analysis of news about: ${topic}`,
    tools: {
      searchNews: tool({
        description: 'Search for latest news',
        parameters: z.object({
          query: z.string(),
        }),
        execute: async ({ query }) => {
          const news = await fetch(
            `https://newsapi.org/v2/everything?q=${query}&apiKey=${process.env.NEWS_API_KEY}`
          );
          return await news.json();
        },
      }),
    },
  });

  return result.toDataStreamResponse();
}
```

### Real-time Data Dashboard

```typescript
import { streamText, tool } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export async function streamDataInsights(metrics: string[]) {
  const result = await streamText({
    model: openai('gpt-4'),
    prompt: `Analyze these metrics and provide real-time insights: ${metrics.join(', ')}`,
    tools: {
      fetchMetrics: tool({
        description: 'Fetch latest metrics data',
        parameters: z.object({
          metricName: z.string(),
          timeRange: z.string(),
        }),
        execute: async ({ metricName, timeRange }) => {
          const data = await db.metrics.findMany({
            where: { name: metricName, timestamp: { gte: timeRange } },
          });
          return data;
        },
      }),
    },
  });

  return result.toDataStreamResponse();
}
```

---

## Best Practices

### Error Handling

```typescript
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function robustGeneration(prompt: string) {
  try {
    const { text } = await generateText({
      model: openai('gpt-4'),
      prompt,
      maxRetries: 3,
    });
    return { success: true, text };
  } catch (error) {
    console.error('Generation failed:', error);

    // Fallback to cheaper model
    try {
      const { text } = await generateText({
        model: openai('gpt-3.5-turbo'),
        prompt,
      });
      return { success: true, text, fallback: true };
    } catch (fallbackError) {
      return { success: false, error: fallbackError.message };
    }
  }
}
```

### Rate Limiting

```typescript
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '1 m'),
});

export async function POST(req: Request) {
  const { userId } = await auth(req);

  const { success } = await ratelimit.limit(userId);
  if (!success) {
    return new Response('Rate limit exceeded', { status: 429 });
  }

  // Continue with AI generation
  const result = await generateText({ /* ... */ });
  return result.toDataStreamResponse();
}
```

### Cost Monitoring

```typescript
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function generationWithCostTracking(prompt: string, userId: string) {
  const { text, usage } = await generateText({
    model: openai('gpt-4'),
    prompt,
  });

  // Track usage
  await db.usage.create({
    data: {
      userId,
      model: 'gpt-4',
      inputTokens: usage.promptTokens,
      outputTokens: usage.completionTokens,
      cost: calculateCost(usage),
      timestamp: new Date(),
    },
  });

  return text;
}
```

---

This guide covers the most common use cases. For more examples, check the `/examples` directory in the repository.
