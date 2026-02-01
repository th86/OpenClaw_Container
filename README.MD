# OpenClaw in a Container

## Intro

This document records how I setup [OpenClaw](http://openclaw.ai/) (formerly ClawdBot, MoltBot) in a container. 

## Prerequisites

* Docker daemon

* One LLM API token (OpenAI, Anthropic, or OpenRouter) if not using Ollama

* One Telegram bot token

## Setup
```
docker pull ubuntu:24.04
docker run -p 18789:18789 -it ubuntu:24.04 /bin/bash
apt-get update
apt install lsof
apt install systemctl 
apt-get install -y curl
curl -fsSL https://lnkd.in/eJFfmGSQ | bash
```
Choose QuickStart mode
Provide your LLM API token
Provide your Telegram bot token


When prompted:
“How do you want to hatch your bot?” → Select Do this later

```
clawdbot gateway 
```

Don't worry about the "Gateway failed to start" message. Telegram will send you a code

```
clawdbot pairing approve telegram <code_from_telegram>
```

