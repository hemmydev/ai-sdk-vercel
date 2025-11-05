# AI Provider Comparison Guide

## Overview

The Vercel AI SDK supports 23+ AI providers. This guide helps you choose the right provider for your use case.

## Language Model Providers

### OpenAI (`@ai-sdk/openai`)

**Models**: GPT-4, GPT-4 Turbo, GPT-4o, GPT-3.5 Turbo

**Strengths**:
- Industry-leading performance
- Excellent instruction following
- Vision capabilities (GPT-4V)
- Function calling support
- Large context windows (up to 128K tokens)
- Reliable and stable API

**Best For**:
- Production applications requiring high quality
- Complex reasoning tasks
- Multimodal applications (text + images)
- Applications requiring structured outputs

**Pricing**: $$$ (Premium)

**Usage**:
```typescript
import { openai } from '@ai-sdk/openai';

const result = await generateText({
  model: openai('gpt-4'),
  prompt: 'Your prompt here',
});
```

**Key Features**:
- Embeddings: `text-embedding-3-small`, `text-embedding-3-large`
- Reasoning models: `o1-preview`, `o1-mini`
- Vision: `gpt-4-vision-preview`
- Fine-tuning support

---

### Anthropic (`@ai-sdk/anthropic`)

**Models**: Claude 3.5 Sonnet, Claude 3 Opus, Claude 3 Sonnet, Claude 3 Haiku

**Strengths**:
- Largest context windows (up to 200K tokens)
- Strong at complex analysis and reasoning
- Extended thinking mode
- Excellent for long documents
- Strong safety features
- High-quality code generation

**Best For**:
- Long document analysis
- Complex reasoning tasks
- Code generation and review
- Applications requiring large context
- Safety-critical applications

**Pricing**: $$-$$$ (Mid to Premium)

**Usage**:
```typescript
import { anthropic } from '@ai-sdk/anthropic';

const result = await generateText({
  model: anthropic('claude-3-5-sonnet-20241022'),
  prompt: 'Your prompt here',
});
```

**Key Features**:
- Extended context: Up to 200K tokens
- Thinking mode for complex reasoning
- Vision capabilities
- Strong function calling

---

### Google AI (`@ai-sdk/google`)

**Models**: Gemini 1.5 Pro, Gemini 1.5 Flash, Gemini 2.0

**Strengths**:
- Native multimodal (text, image, audio, video)
- Fast inference
- Code execution capabilities
- Large context (up to 2M tokens in some models)
- Cost-effective
- Integration with Google Cloud

**Best For**:
- Multimodal applications
- Video understanding
- Cost-sensitive applications
- Google Cloud ecosystem integration
- Real-time applications

**Pricing**: $-$$ (Budget to Mid)

**Usage**:
```typescript
import { google } from '@ai-sdk/google';

const result = await generateText({
  model: google('gemini-1.5-pro'),
  prompt: 'Your prompt here',
});
```

**Key Features**:
- Native video understanding
- Code execution in sandbox
- Embeddings support
- Grounding with Google Search

---

### Groq (`@ai-sdk/groq`)

**Models**: Mixtral, Llama 3, Llama 3.1, Gemma

**Strengths**:
- Ultra-fast inference (500+ tokens/second)
- Open-source models
- Very low latency
- Cost-effective
- No rate limits on some tiers

**Best For**:
- Real-time applications
- High-throughput workloads
- Streaming applications
- Cost-sensitive projects
- Development and testing

**Pricing**: $ (Budget)

**Usage**:
```typescript
import { groq } from '@ai-sdk/groq';

const result = await generateText({
  model: groq('mixtral-8x7b-32768'),
  prompt: 'Your prompt here',
});
```

**Key Features**:
- Fastest inference in the industry
- Browser search tools built-in
- Open-source model support
- Free tier available

---

### Mistral AI (`@ai-sdk/mistral`)

**Models**: Mistral Large, Mistral Medium, Mistral Small, Mistral Nemo

**Strengths**:
- European AI provider
- Strong multilingual support
- Cost-effective
- Function calling support
- Open-source options
- GDPR compliance

**Best For**:
- European deployments
- Multilingual applications
- Cost-sensitive projects
- Privacy-conscious applications

**Pricing**: $-$$ (Budget to Mid)

**Usage**:
```typescript
import { mistral } from '@ai-sdk/mistral';

const result = await generateText({
  model: mistral('mistral-large-latest'),
  prompt: 'Your prompt here',
});
```

**Key Features**:
- Strong European language support
- Embeddings available
- JSON mode for structured outputs
- Both cloud and self-hosted options

---

### Cohere (`@ai-sdk/cohere`)

**Models**: Command R+, Command R, Command

**Strengths**:
- Enterprise-focused
- Excellent embeddings
- Built-in reranking
- RAG-optimized
- Multilingual support (100+ languages)
- Grounded generation

**Best For**:
- Search and RAG applications
- Enterprise deployments
- Multilingual applications
- Document retrieval systems

**Pricing**: $$-$$$ (Mid to Premium)

**Usage**:
```typescript
import { cohere } from '@ai-sdk/cohere';

// Text generation
const result = await generateText({
  model: cohere('command-r-plus'),
  prompt: 'Your prompt here',
});

// Embeddings
const { embeddings } = await embedMany({
  model: cohere.embedding('embed-english-v3.0'),
  values: documents,
});

// Reranking
const { ranked } = await rerank({
  model: cohere.reranker('rerank-english-v3.0'),
  query: 'user question',
  documents: searchResults,
});
```

**Key Features**:
- Best-in-class embeddings
- Native reranking support
- RAG-optimized models
- Citation support

---

### Azure OpenAI (`@ai-sdk/azure`)

**Models**: Azure-hosted OpenAI models

**Strengths**:
- Enterprise security and compliance
- Private deployment
- SLA guarantees
- Integration with Azure services
- GDPR/HIPAA compliance
- Regional deployment options

**Best For**:
- Enterprise applications
- Regulated industries (healthcare, finance)
- Azure ecosystem integration
- Data sovereignty requirements

**Pricing**: $$$ (Premium + Azure costs)

**Usage**:
```typescript
import { azure } from '@ai-sdk/azure';

const result = await generateText({
  model: azure('gpt-4'),
  prompt: 'Your prompt here',
  // Configured with Azure credentials
});
```

---

### AWS Bedrock (`@ai-sdk/amazon-bedrock`)

**Models**: Claude, Llama, Mistral, Cohere on AWS

**Strengths**:
- Managed AWS service
- Multiple model access
- AWS ecosystem integration
- Enterprise features
- Pay-as-you-go pricing
- No infrastructure management

**Best For**:
- AWS-native applications
- Multi-model deployments
- Enterprise AWS customers
- Regulated workloads

**Pricing**: Variable (depends on model)

**Usage**:
```typescript
import { bedrock } from '@ai-sdk/amazon-bedrock';

const result = await generateText({
  model: bedrock('anthropic.claude-3-sonnet-20240229-v1:0'),
  prompt: 'Your prompt here',
});
```

---

### Perplexity (`@ai-sdk/perplexity`)

**Models**: Sonar models (Small, Medium, Large)

**Strengths**:
- Built-in web search
- Real-time information
- Citation support
- Up-to-date knowledge
- Research-optimized

**Best For**:
- Research applications
- Question answering with citations
- Real-time information needs
- Fact-checking applications

**Pricing**: $$ (Mid)

**Usage**:
```typescript
import { perplexity } from '@ai-sdk/perplexity';

const result = await generateText({
  model: perplexity('sonar-large-online'),
  prompt: 'What are the latest developments in AI?',
});
```

**Key Features**:
- Real-time web access
- Automatic citations
- Research-focused

---

### xAI (`@ai-sdk/xai`)

**Models**: Grok

**Strengths**:
- Real-time knowledge
- Access to X/Twitter data
- Strong reasoning
- Conversational

**Best For**:
- Applications needing X/Twitter context
- Real-time information
- Conversational AI

**Pricing**: $$ (Mid)

**Usage**:
```typescript
import { xai } from '@ai-sdk/xai';

const result = await generateText({
  model: xai('grok-beta'),
  prompt: 'Your prompt here',
});
```

---

### DeepSeek (`@ai-sdk/deepseek`)

**Models**: DeepSeek Chat, DeepSeek Coder

**Strengths**:
- Open-source models
- Strong code generation
- Cost-effective
- Latest research

**Best For**:
- Code generation
- Cost-sensitive projects
- Development and testing

**Pricing**: $ (Budget)

**Usage**:
```typescript
import { deepseek } from '@ai-sdk/deepseek';

const result = await generateText({
  model: deepseek('deepseek-chat'),
  prompt: 'Your prompt here',
});
```

---

## Multimodal Providers

### Speech-to-Text

| Provider | Package | Best For | Pricing |
|----------|---------|----------|---------|
| Deepgram | `@ai-sdk/deepgram` | Real-time transcription, low latency | $$ |
| AssemblyAI | `@ai-sdk/assemblyai` | Speaker diarization, meeting transcription | $$ |
| ElevenLabs | `@ai-sdk/elevenlabs` | High accuracy, multilingual | $$$ |
| RevAI | `@ai-sdk/revai` | Human-level accuracy | $$$ |
| Gladia | `@ai-sdk/gladia` | European provider, GDPR | $$ |

### Text-to-Speech

| Provider | Package | Best For | Pricing |
|----------|---------|----------|---------|
| ElevenLabs | `@ai-sdk/elevenlabs` | Natural voices, voice cloning | $$$ |
| LMNT | `@ai-sdk/lmnt` | Low latency, streaming | $$ |
| Google Cloud | `@ai-sdk/google` | Multilingual, cost-effective | $ |

### Image Generation

| Provider | Package | Best For | Pricing |
|----------|---------|----------|---------|
| Luma AI | `@ai-sdk/luma` | High quality (Photon models) | $$$ |
| FAL | `@ai-sdk/fal` | Fast generation, video support | $$ |
| Replicate | `@ai-sdk/replicate` | Community models, flexibility | $-$$ |

---

## Decision Matrix

### By Use Case

| Use Case | Recommended Provider | Alternative |
|----------|---------------------|-------------|
| **Chatbots** | OpenAI (GPT-4) | Anthropic (Claude) |
| **Code Generation** | OpenAI (GPT-4) | DeepSeek Coder |
| **Long Documents** | Anthropic (Claude) | Google (Gemini) |
| **Real-time Apps** | Groq | Mistral |
| **Multimodal** | Google (Gemini) | OpenAI (GPT-4V) |
| **RAG/Search** | Cohere | OpenAI |
| **Enterprise** | Azure OpenAI | AWS Bedrock |
| **Cost-Sensitive** | Groq | Mistral |
| **Research** | Perplexity | OpenAI |
| **Voice Apps** | ElevenLabs | Deepgram |

### By Priority

**Prioritize Quality**: OpenAI > Anthropic > Google

**Prioritize Speed**: Groq > Google > Mistral

**Prioritize Cost**: Groq > Mistral > DeepSeek

**Prioritize Context**: Anthropic > Google > OpenAI

**Prioritize Multimodal**: Google > OpenAI > Anthropic

**Prioritize Privacy**: Azure > AWS Bedrock > Mistral (EU)

---

## Provider Switching

One of the AI SDK's key features is easy provider switching:

```typescript
// Development with Groq (fast, cheap)
const devModel = groq('mixtral-8x7b-32768');

// Production with OpenAI (high quality)
const prodModel = openai('gpt-4');

// Use the same code
const result = await generateText({
  model: process.env.NODE_ENV === 'production' ? prodModel : devModel,
  prompt: 'Your prompt',
});
```

## Cost Optimization Strategies

### 1. Model Cascading

```typescript
// Try cheaper model first, fallback to expensive
let result;
try {
  result = await generateText({
    model: groq('mixtral-8x7b-32768'),
    prompt,
  });
} catch (error) {
  result = await generateText({
    model: openai('gpt-4'),
    prompt,
  });
}
```

### 2. Task-Based Routing

```typescript
function getModel(taskComplexity: 'simple' | 'medium' | 'complex') {
  switch (taskComplexity) {
    case 'simple':
      return groq('llama-3-8b');
    case 'medium':
      return mistral('mistral-medium');
    case 'complex':
      return openai('gpt-4');
  }
}

const result = await generateText({
  model: getModel(analyzeComplexity(prompt)),
  prompt,
});
```

### 3. Vercel AI Gateway Routing

```typescript
// Gateway handles routing based on cost/performance
const result = await generateText({
  model: 'openai/gpt-4', // Gateway routes intelligently
  prompt,
});
```

## Performance Comparison

### Latency (Time to First Token)

1. **Groq**: ~50-100ms (Fastest)
2. **Google Gemini**: ~200-400ms
3. **Mistral**: ~300-500ms
4. **OpenAI**: ~500-800ms
5. **Anthropic**: ~600-1000ms

### Throughput (Tokens per Second)

1. **Groq**: 500+ tokens/sec
2. **Google Gemini**: 100-200 tokens/sec
3. **OpenAI**: 50-100 tokens/sec
4. **Mistral**: 50-100 tokens/sec
5. **Anthropic**: 40-80 tokens/sec

*Note: These are approximate values and vary based on model size, load, and region*

## Conclusion

- **Start with**: OpenAI or Anthropic for quality, Groq for development
- **Scale with**: Vercel AI Gateway for intelligent routing
- **Optimize with**: Task-based model selection
- **Enterprise**: Azure OpenAI or AWS Bedrock

The AI SDK makes it easy to try different providers and switch based on your needs without code changes.
