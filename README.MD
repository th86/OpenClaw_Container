# OpenClaw in a Container

## Intro

This document records how I setup [OpenClaw](http://openclaw.ai/) (formerly ClawdBot, MoltBot) in a container. 

## Prerequisites

* Docker daemon

* One LLM API token (OpenAI, Anthropic, or OpenRouter) if not using Ollama

* One Telegram bot token

## Setup with a remote LLM provider
```
docker pull ubuntu:24.04
docker run -p 18789:18789 -it ubuntu:24.04 /bin/bash
apt-get update
apt install lsof
apt install systemctl 
apt-get install -y curl
curl -fsSL https://openclaw.ai/install.sh | bash
```
Choose `QuickStart` mode

Provide your LLM API token

Provide your Telegram bot token


When prompted:
“How do you want to hatch your bot?” → Select "Do this later"

```
openclaw gateway start
```

Don't worry about the "Gateway failed to start" message. Telegram will send you a code

```
openclaw pairing approve telegram <code_from_telegram>
```

## Setup with [Ollama](https://www.ollama.com/) (local LLM)

```
docker run -p 18789:18789 -p 11434:11434 -it ubuntu:24.04 /bin/bash
```

```
apt-get update
apt-get install curl zstd
apt install lsof
apt install systemctl
apt install nano
curl -fsSL https://ollama.com/install.sh | sh
```

Pull the smallest tool-calling model `qwen3:0.6b` (600 MB)
```
systemctl start ollama
ollama pull qwen3:0.6b
```

Test the Ollama server
```
curl http://localhost:11434/api/generate -d '{
  "model": "qwen3:0.6b",
  "prompt": "Why is the sky blue?",
  "stream": false
}'
```

Install OpenClaw
```
curl -fsSL https://openclaw.ai/install.sh | bash
```

When prompted:
"Model/auth provider → "Skip for now"

When prompted:
"Filter models by provider" → "Ollama"

When prompted:
“How do you want to hatch your bot?” → Select "Do this later"

```
ollama launch openclaw
```

Don't worry about the "Gateway failed to start" message. Telegram will send you a code

```
openclaw pairing approve telegram <code_from_telegram>
```

## Troubleshooting

* No response from Telegram bot, or getting "gateway refused to connection" error 
Because OpenClaw daemons can hide behind a defunct process, run

```
ps -ef
```

Then

```
kill -9 <PID with anything related to OpenClaw>
```











