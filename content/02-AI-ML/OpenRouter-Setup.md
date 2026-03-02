# OpenRouter Setup Guide

**Flexible AI model access through a single API - your gateway to 200+ models**

---

## 🎯 What is OpenRouter?

**OpenRouter is a unified API for accessing multiple AI models:**

- ✅ **One API key** → 200+ models (Claude, GPT, Gemini, Llama, etc.)
- ✅ **Cost optimization** → Switch models based on task complexity
- ✅ **No vendor lock-in** → Change providers without code changes
- ✅ **Transparent pricing** → See exact costs per model
- ✅ **Fallback options** → Auto-retry with different model if one fails

**Use case for AIDAN:** Maximum flexibility at optimal cost

---

## 🚀 Initial Setup

### 1. Create Account

1. Go to: **openrouter.ai**
2. Sign up with:
   - Google account (easiest)
   - GitHub account
   - Email
3. Verify email (if using email signup)

### 2. Add Payment Method

1. Navigate to: **Settings** → **Billing**
2. Add credit card or payment method
3. **Set spending limit:** $50/month (recommended starting point)
4. Enable email alerts:
   - 50% of limit ($25)
   - 75% of limit ($37.50)
   - 90% of limit ($45)

### 3. Generate API Key

1. Go to: **Settings** → **Keys**
2. Click **"Create Key"**
3. Name: `AIDAN-Core-Model`
4. Permissions: **All** (or select specific models if preferred)
5. **Copy key** (format: `sk-or-v1-...`)
6. **Save in password manager:**
```
   Title: OpenRouter API - AIDAN
   API Key: sk-or-v1-...
   Purpose: AI model access for AIDAN
   Created: 2026-02-16
   Spending limit: $50/month
```

---

## 🎨 Model Selection

### Understanding Model Naming

**Format:** `provider/model-name`

**Examples:**
```
anthropic/claude-sonnet-4-20250514      # Claude Sonnet 4
openai/gpt-4-turbo                      # GPT-4 Turbo
google/gemini-pro-1.5                   # Gemini Pro
meta-llama/llama-3.1-70b-instruct       # Llama 3.1
deepseek/deepseek-chat                  # DeepSeek
```

---

### Recommended Models by Use Case

#### **For Deep Reasoning (AIDAN Core)**

**Claude Sonnet 4** (Recommended)
```
Model: anthropic/claude-sonnet-4-20250514
Cost: $3 input / $15 output per million tokens
Use: Complex thinking, philosophical discussions, strategic planning
```

**Claude Opus 4.5** (Premium option)
```
Model: anthropic/claude-opus-4-5-20251101
Cost: $15 input / $75 output per million tokens
Use: Highest quality reasoning, critical decisions
```

#### **For Quick Tasks (Cost Optimization)**

**DeepSeek V3**
```
Model: deepseek/deepseek-chat
Cost: $0.27 input / $1.10 output per million tokens
Use: Information retrieval, simple questions, routine tasks
Savings: ~90% cheaper than Claude
```

**Gemini Flash**
```
Model: google/gemini-flash-1.5
Cost: $0.075 input / $0.30 output per million tokens
Use: Very quick responses, simple automation
Savings: ~95% cheaper than Claude
```

#### **For Specialized Tasks**

**GPT-4 Turbo** (Code generation)
```
Model: openai/gpt-4-turbo
Cost: $10 input / $30 output per million tokens
Use: Code writing, technical documentation
```

**Llama 3.1 70B** (Open source, privacy)
```
Model: meta-llama/llama-3.1-70b-instruct
Cost: $0.52 input / $0.75 output per million tokens
Use: When you want open-source model, good quality
```

---

## ⚙️ Configure in OpenClaw

### Method 1: Via OpenClaw Configure
```bash
# SSH to VPS
ssh aidan@100.x.x.x

# Run configuration
openclaw configure
```

**Navigate menu:**
1. **Select:** Model
2. **Provider:** OpenRouter (or Custom API)
3. **API Key:** Paste your `sk-or-v1-...` key
4. **Model:** `anthropic/claude-sonnet-4-20250514`
5. **Save**

### Method 2: Direct Config File Edit
```bash
# Edit OpenClaw config
micro ~/.openclaw/openclaw.json
```

**Add/modify these fields:**
```json
{
  "model": {
    "provider": "openrouter",
    "apiKey": "sk-or-v1-YOUR_KEY_HERE",
    "model": "anthropic/claude-sonnet-4-20250514",
    "baseURL": "https://openrouter.ai/api/v1"
  }
}
```

**Save:** `Ctrl+S`, Quit: `Ctrl+Q`

### Method 3: Environment Variables
```bash
# Edit bash profile
micro ~/.bashrc
```

**Add at bottom:**
```bash
# OpenRouter Configuration
export OPENROUTER_API_KEY="sk-or-v1-YOUR_KEY_HERE"
export OPENROUTER_MODEL="anthropic/claude-sonnet-4-20250514"
```

**Save, then reload:**
```bash
source ~/.bashrc
```

---

## 🧪 Testing Your Setup

### Test 1: Verify API Key
```bash
# Test OpenRouter connection
curl https://openrouter.ai/api/v1/models \
  -H "Authorization: Bearer YOUR_API_KEY" \
  | head -20
```

**Expected:** List of available models (JSON response)

### Test 2: Send Test Request
```bash
curl https://openrouter.ai/api/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "anthropic/claude-sonnet-4-20250514",
    "messages": [{"role": "user", "content": "Say hello in one word"}]
  }'
```

**Expected:** JSON response with "Hello" or similar

### Test 3: Test via AIDAN (Telegram)

**In Telegram → @AIDANsome_BOT:**
```
What AI model are you currently using?
```

**Expected response:**
```
I'm Claude Sonnet 4 from Anthropic (via OpenRouter).
```

---

## 💰 Cost Management

### Understanding Pricing

**Tokens = Units of text**
- ~4 characters = 1 token
- ~750 words = 1000 tokens

**Example conversation:**
```
Your message: "Explain quantum computing" (4 tokens)
AIDAN response: 500-word explanation (~650 tokens)

Cost with Claude Sonnet 4:
Input: 4 tokens × $3 / 1M = $0.000012
Output: 650 tokens × $15 / 1M = $0.00975
Total: ~$0.01 per exchange
```

### Cost Optimization Strategies

#### **Strategy 1: Tiered Model Usage**

**Expensive model (Claude Sonnet 4):**
- Complex reasoning
- Important decisions
- Creative work
- Deep analysis

**Cheap model (DeepSeek V3):**
- Simple questions
- Information lookup
- Routine tasks
- Quick confirmations

**Potential savings:** 70-90%

#### **Strategy 2: Context Management**

**Reduce input tokens:**
- Don't send entire conversation history every time
- Summarize past context when needed
- Clear context for new topics

**Example:**
```
Bad: Send 50 messages of history (5000 tokens × $3 = $0.015)
Good: Summarize to 200 tokens ($0.0006)
Savings: 96%
```

#### **Strategy 3: Model Fallback**

**Set fallback chain:**
1. Try Claude Sonnet 4 (primary)
2. If rate limited → GPT-4 Turbo
3. If both fail → DeepSeek V3

**In OpenRouter:**
```json
{
  "models": [
    "anthropic/claude-sonnet-4-20250514",
    "openai/gpt-4-turbo",
    "deepseek/deepseek-chat"
  ]
}
```

---

## 📊 Monitoring Usage

### OpenRouter Dashboard

1. **Go to:** openrouter.ai/activity
2. **View:**
   - Requests per day
   - Cost breakdown by model
   - Token usage
   - Error rates

### Set Up Alerts

**In OpenRouter settings:**
- Daily spend limit: $5
- Weekly limit: $20
- Monthly limit: $50
- Email when approaching limits

### Monthly Review

**Track metrics:**
- Total cost
- Cost per model
- Average tokens per request
- Most expensive conversations

**Optimize based on data:**
- Switch expensive tasks to cheaper models
- Identify patterns in usage
- Adjust spending limits

---

## 🔧 Advanced Configuration

### Custom Headers

**For tracking in OpenRouter:**
```json
{
  "headers": {
    "HTTP-Referer": "https://aidan.danvinci.ai",
    "X-Title": "AIDAN Assistant"
  }
}
```

**Benefits:**
- Appears in OpenRouter dashboard
- Track usage by application
- Credits shown if applicable

### Rate Limiting

**Prevent overuse:**
```json
{
  "rateLimit": {
    "maxRequestsPerMinute": 20,
    "maxTokensPerMinute": 100000
  }
}
```

### Caching (OpenRouter feature)

**Some models support prompt caching:**
- Reduces costs for repeated prompts
- Automatically enabled for supported models
- Check model details on OpenRouter

---

## 🚨 Troubleshooting

### "Unauthorized" Error

**Problem:** API key not recognized

**Solution:**
```bash
# Verify key is correct
echo $OPENROUTER_API_KEY

# Check in OpenClaw config
micro ~/.openclaw/openclaw.json

# Test key manually
curl https://openrouter.ai/api/v1/models \
  -H "Authorization: Bearer YOUR_KEY"
```

### "Model not found" Error

**Problem:** Model name incorrect

**Solution:**
- Check exact model name on openrouter.ai/models
- Format must be: `provider/model-name`
- Case-sensitive!

**Example:**
```
❌ claude-sonnet-4
❌ anthropic/claude-sonnet-4
✅ anthropic/claude-sonnet-4-20250514
```

### Rate Limit Exceeded

**Problem:** Too many requests

**Solution:**
- Check OpenRouter dashboard for limits
- Free tier: Limited requests per day
- Paid tier: Based on spending limit
- Add payment method to increase limits

### High Costs

**Problem:** Unexpected charges

**Solution:**
```bash
# Check recent activity
# Go to: openrouter.ai/activity

# Identify expensive requests
# Look for:
- Very long responses (high output tokens)
- Expensive models used unnecessarily
- Repeated failed requests

# Implement fixes:
- Set stricter spending limits
- Switch to cheaper models for routine tasks
- Add response length limits in prompts
```

---

## 🎯 Recommended Setup for AIDAN

**Balanced approach:**

### Primary Model
```
anthropic/claude-sonnet-4-20250514
Use: 80% of interactions
Cost: ~$15-25/month for moderate use
```

### Fallback/Quick Tasks
```
deepseek/deepseek-chat
Use: 20% of interactions (simple queries)
Cost: ~$2-3/month
```

### Total Expected Cost
```
$17-28/month for AI models
+ $7/month VPS
= $24-35/month total

vs ChatGPT Pro: $200/month
Savings: ~$165/month (83% cheaper)
```

---

## 📚 Resources

**OpenRouter:**
- Dashboard: openrouter.ai
- Models: openrouter.ai/models
- Pricing: openrouter.ai/docs/pricing
- API Docs: openrouter.ai/docs

**Model Comparisons:**
- LLM leaderboards (search "LLM arena leaderboard")
- Reddit: r/LocalLLaMA
- Anthropic docs: docs.anthropic.com

---

**Related Notes:**
- [[AIDAN-Setup-Guide]] - Initial configuration
- [[AIDAN-Troubleshooting]] - Common issues
- [[Linux-Commands-Cheatsheet]] - Terminal commands for config

---

**Tags:** #ai #models #openrouter #api #configuration #quick-ref

**Last updated:** 2026-02-16