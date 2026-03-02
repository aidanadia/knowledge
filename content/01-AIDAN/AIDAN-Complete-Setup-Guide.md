# AIDAN Complete Setup Guide

**Your Journey from Zero to SuperhumAIn AI Assistant**

---

## 📖 Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Phase 1: VPS Setup](#phase-1-vps-setup)
4. [Phase 2: Security Hardening](#phase-2-security-hardening)
5. [Phase 3: OpenClaw Installation](#phase-3-openclaw-installation)
6. [Phase 4: Model Configuration](#phase-4-model-configuration)
7. [Phase 5: Telegram Integration](#phase-5-telegram-integration)
8. [Phase 6: Voice Setup](#phase-6-voice-setup)
9. [Troubleshooting](#troubleshooting)
10. [Next Steps](#next-steps)

---

## Overview

This guide documents the complete process of building AIDAN (AI DAN) - a secure, autonomous AI assistant with:

- ✅ Enterprise-grade security (Tailscale VPN, SSH hardening)
- ✅ Flexible AI models (via OpenRouter)
- ✅ 24/7 cloud operation (Hostinger VPS)
- ✅ Voice capabilities (ElevenLabs)
- ✅ Telegram interface (accessible anywhere)

**Philosophy:** This isn't just a tutorial - it's understanding WHY each step matters.

---

## Prerequisites

### Accounts Needed

- [ ] Hostinger account (VPS hosting)
- [ ] Tailscale account (VPN)
- [ ] Telegram account (interface)
- [ ] OpenRouter account (AI models)
- [ ] Anthropic account (Claude API - optional)
- [ ] ElevenLabs account (voice - optional)

### Tools Needed

- [ ] Computer with SSH capability
- [ ] Password manager (for API keys)
- [ ] ~$200 initial investment (VPS for 2 years)
- [ ] ~$20-40/month ongoing (AI + VPS)

---

## Phase 1: VPS Setup

### Why VPS?

**Local vs Cloud decision:**
- Cloud VPS isolates from home network
- 24/7 uptime without home hardware
- Disposable if compromised
- Remote access from anywhere

### 1.1 Purchase Hostinger VPS

**Recommended Plan:** KVM 2
- **Cost:** $6.99/month (promotional, renews at $12.99)
- **Specs:** 2 vCPU, 8GB RAM, 100GB NVMe
- **Location:** US East (optimal for North America)

**Steps:**
1. Go to hostinger.com
2. Navigate to VPS hosting
3. Select KVM 2 plan
4. Choose billing: 24 months (best discount)
5. Location: US East (New York/Ashburn)
6. Operating System: **Debian 13** (NOT Docker/WordPress)
7. Complete purchase

**Wait ~10 minutes for provisioning**

### 1.2 Initial Access

**Via Hostinger Dashboard:**
1. Login to hpanel.hostinger.com
2. Click on your VPS
3. Note your server details:
   - Hostname: srv[number].hstgr.cloud
   - IP address: xxx.xxx.xxx.xxx
   - Root password: (generate strong password, save in password manager)

**Access via browser terminal:**
- Click "Terminal" button in dashboard
- Automatically logged in as root

### 1.3 Initial System Setup
```bash
# Update system
apt update && apt upgrade -y

# Install essential tools
apt install -y curl sudo ufw nano

# Verify OS
cat /etc/os-release
# Should show: Debian GNU/Linux 13 (trixie)
```

---

## Phase 2: Security Hardening

### Why Security First?

- Exposed VPS = attacked within minutes
- Tailscale provides zero-trust access
- No public SSH exposure needed

### 2.1 Install Tailscale VPN

**On VPS:**
```bash
# Install Tailscale
curl -fsSL https://tailscale.com/install.sh | sh

# Start Tailscale
tailscale up --ssh
```

**You'll see authentication URL - copy it**

**In browser:**
1. Paste the Tailscale auth URL
2. Sign in with:
   - Google account
   - Microsoft account  
   - Email
3. Authorize the VPS connection

**Verify connection:**
```bash
tailscale status
```

**Should show:**
- Your VPS with 100.x.x.x IP (Tailscale IP)
- Status: connected

**Note your Tailscale IP - you'll need it!**

### 2.2 Create Non-Root User
```bash
# Create user 'aidan'
adduser aidan

# Set strong password (save in password manager)

# Add to sudo group
usermod -aG sudo aidan

# Switch to aidan user
su - aidan
```

**Now you're operating as `aidan@srv[number]`**

### 2.3 SSH Hardening (Optional but Recommended)
```bash
# Edit SSH config
sudo nano /etc/ssh/sshd_config
```

**Add/modify these lines:**
```
# Listen only on Tailscale IP
ListenAddress 100.x.x.x

# Disable root login
PermitRootLogin no

# Disable password authentication (after SSH keys setup)
PasswordAuthentication no

# Only allow aidan user
AllowUsers aidan
```

**Save:** Ctrl+X, Y, Enter

**Restart SSH:**
```bash
sudo systemctl restart ssh
```

### 2.4 Configure Hostinger Firewall

**In Hostinger dashboard:**
1. VPS → Security → Firewall
2. Create rule:
   - **Protocol:** UDP
   - **Port:** 41641 (Tailscale)
   - **Source:** Anywhere
3. Click "Synchronize"

**All other ports blocked = only Tailscale access**

---

## Phase 3: OpenClaw Installation

### 3.1 Install OpenClaw

**As user `aidan`:**
```bash
# Get installation script from openclaw.ai
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Follow prompts:**
- Installation method: **Default/Recommended**
- Configuration: **Manual** (we'll configure separately)

**Installation takes 5-10 minutes**

### 3.2 Verify Installation
```bash
# Check OpenClaw version
openclaw --version

# Check gateway status
openclaw gateway status
```

---

## Phase 4: Model Configuration

### 4.1 Choose Your AI Provider

**Options:**

**A) OpenRouter (Recommended)**
- Flexibility: Access 200+ models
- Cost optimization: Switch models based on task
- Single API key for multiple providers

**B) Direct Anthropic (Claude)**
- Best reasoning quality
- Simpler setup
- Slightly cheaper for Claude Sonnet specifically

**C) Direct OpenAI (GPT-4)**
- Fast responses
- Good quality
- Voice restrictions apply

**This guide uses OpenRouter for flexibility**

### 4.2 Get OpenRouter API Key

1. Go to openrouter.ai
2. Sign up/log in
3. Navigate to Keys
4. Create new key: "AIDAN Core Model"
5. Copy key (starts with `sk-or-...`)
6. Save in password manager

### 4.3 Configure OpenClaw
```bash
openclaw configure
```

**Navigate menu:**

1. **Select: Model**
2. **Provider:** OpenRouter (or select "Custom" if not listed)
3. **API Key:** Paste your OpenRouter key
4. **Model:** `anthropic/claude-sonnet-4-20250514`
   - Format: `provider/model-name` for OpenRouter
5. **Save and continue**

### 4.4 Configure Gateway

**In same configuration menu:**

1. **Select: Gateway**
2. **Port:** 18789 (default)
3. **Bind:** Loopback (127.0.0.1)
4. **Authentication:** Token-based
5. **Save**

---

## Phase 5: Telegram Integration

### 5.1 Create Telegram Bot

**On your phone/computer with Telegram:**

1. Search for: `@BotFather`
2. Start chat, send: `/newbot`
3. Follow prompts:
   - Bot name: `AIDAN` (or your choice)
   - Username: `AIDANsome_BOT` (must end in 'bot')
4. **Copy the bot token** (looks like: `123456:ABC-DEF...`)
5. **Save token in password manager**
6. **DELETE the message** with token from Telegram (security)

### 5.2 Configure Telegram in OpenClaw
```bash
openclaw configure
```

**Navigate:**

1. **Select: Channels**
2. **Select: Telegram**
3. **Bot token:** Paste your Telegram bot token
4. **DM pairing policy:** Pairing required
5. **Save**

### 5.3 Pair Your Telegram Account

**In Telegram:**
1. Search for your bot: `@AIDANsome_BOT`
2. Press "Start"
3. Bot sends pairing code (format: `ABCD1234`)

**On VPS:**
```bash
# Approve pairing
openclaw pairing approve telegram [PAIRING_CODE]

# Example:
# openclaw pairing approve telegram 27VAP4WA
```

### 5.4 Test AIDAN

**In Telegram, send:**
```
Hey AIDAN, introduce yourself
```

**Expected response:**
AIDAN responds with AI-generated introduction

**✅ If working:** AIDAN is operational!

---

## Phase 6: Voice Setup (Optional)

### 6.1 Voice Options

**A) Generic ElevenLabs Voice (Easy)**
- Professional pre-made voices
- No cloning needed
- Quick setup

**B) Custom Voice Clone (Advanced)**
- Your own voice or chosen voice
- Requires direct SAG usage
- AI API policies block this through standard channels

**This guide covers Option A**

### 6.2 Get ElevenLabs API Key

1. Go to elevenlabs.io
2. Sign up (free tier available)
3. Navigate to Profile → API Keys
4. Create key
5. Save in password manager

### 6.3 Configure Voice in OpenClaw
```bash
# Set environment variables
nano ~/.bashrc
```

**Add at bottom:**
```bash
# ElevenLabs Voice Configuration
export ELEVENLABS_API_KEY="your-elevenlabs-key-here"
export ELEVENLABS_VOICE_ID="21m00Tcm4TlvDq8ikWAM"  # Default voice
export ELEVENLABS_MODEL_ID="eleven_monolingual_v1"
```

**Save, then reload:**
```bash
source ~/.bashrc
```

### 6.4 Install SAG (Text-to-Speech Tool)

**Note:** SAG requires Homebrew
```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add Homebrew to PATH
echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.bashrc
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"

# Install SAG
npm install -g @openclaw/sag
```

### 6.5 Test Voice
```bash
# Test SAG directly
sag "Hello, this is AIDAN testing voice output" -o test.mp3

# If successful, test.mp3 is created
```

**Note:** AI models (Claude, GPT-4) currently block automated voice cloning through their APIs. Voice must be triggered outside of AI or use generic voices.

---

## Troubleshooting

### Gateway Issues

**Problem:** `gateway connect failed: device token mismatch`

**Solution:**
```bash
# Stop gateway
systemctl --user stop openclaw-gateway

# Kill processes
pkill -f openclaw

# Restart
systemctl --user start openclaw-gateway

# Check status
openclaw gateway status
```

### Telegram Not Responding

**Check pairing:**
```bash
openclaw pairing list
```

**Verify bot token:**
```bash
openclaw configure
# Navigate to Channels → Telegram
# Verify token is correct
```

### Model Not Working

**Check API key:**
```bash
# Test OpenRouter connection
curl https://openrouter.ai/api/v1/models \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Verify model name:**
- OpenRouter format: `provider/model-name`
- Example: `anthropic/claude-sonnet-4-20250514`

### Voice Issues

**SAG not found:**
```bash
# Check if SAG installed
which sag

# If not found, check Homebrew
brew list | grep sag
```

**Voice not generating:**
- Verify ElevenLabs API key
- Check environment variables: `echo $ELEVENLABS_API_KEY`
- Test SAG directly first

---

## Next Steps

### Immediate

- [ ] Set up Tailscale on your other devices
- [ ] Configure Claude to use AIDAN for daily tasks
- [ ] Add more OpenClaw skills (web search, calendar, etc.)

### Short-term

- [ ] Document your workflows in Obsidian
- [ ] Set up email integration (bot-only account)
- [ ] Explore OpenRouter model options
- [ ] Fine-tune system prompts

### Long-term

- [ ] Build AAA product for market
- [ ] Create video tutorials
- [ ] Develop DANvinci brand
- [ ] Help other burned-out professionals

---

## Philosophy Reminders

**SuperhumAIn Principles:**
- BEING over DOING (AI handles tasks, you provide direction)
- Trust nothing, verify everything (zero-trust architecture)
- First principles thinking (understand WHY, not just HOW)
- Generalist mindset (connect dots across domains)

**AIDAN's Role:**
- Your cognitive prosthetic
- Execution engine (handles DOING)
- 24/7 accessible extension of yourself
- Aligned with YOUR values and philosophy

---

## Resources

**Documentation:**
- OpenClaw: docs.openclaw.ai
- Tailscale: tailscale.com/kb
- OpenRouter: openrouter.ai/docs
- ElevenLabs: elevenlabs.io/docs

**Communities:**
- OpenClaw Discord
- r/selfhosted
- Anthropic Discord

**Your Journey:**
- This conversation: [bookmark this Claude chat]
- AIDAN Hero's Journey: [[AIDAN-Heros-Journey]]
- Philosophy: [[SuperhumAIn-Philosophy]]

---

**Built with:** 🐅 Tiger energy, 🧠 First principles thinking, 🎨 DANvinci spirit

**Remember:** You didn't just follow a tutorial. You UNDERSTOOD the architecture.

---

*Last updated: 2026-02-16*
*Version: 1.0 - Initial documentation*