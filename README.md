# Africa's Talking API Skills

Claude Code skills for the Africa's Talking APIs — SMS, USSD, Voice, and Airtime.

Built by **[Brian Mwangi](https://brianmwangi.dev)**, Community Co-Lead at Africa's Talking.

---

## What Are Skills?

Skills are markdown prompt files that teach an AI assistant the exact API contracts, error codes, and debugging steps for a specific domain. When a skill is active, the AI can:

- Help you implement any Africa's Talking API in any language
- Debug common errors (406 User Blacklisted, auth failures, callback setup issues)
- Create Postman collections for these APIs on request

This repo contains 4 skills:

| Skill | File | What it covers |
|-------|------|----------------|
| Airtime | `airtime.md` | Send airtime, check transaction status |
| SMS | `sms.md` | Bulk SMS (new + legacy), Premium SMS, 406 blacklist fix |
| Voice | `voice.md` | Outbound calls, IVR XML actions, inbound call webhooks |
| USSD | `ussd.md` | CON/END session handling, sandbox setup, ngrok |

---

## Setup for Claude Code Users

### 1. Create the skills folder

Claude Code looks for skills in `~/.claude/skills/`. Create it if it doesn't exist:

```sh
mkdir -p ~/.claude/skills
```

### 2. Download the skills

```sh
# Airtime
curl -o ~/.claude/skills/africastalking-airtime.md \
  https://raw.githubusercontent.com/AI-ML-Community/africastalking-api-skills/main/airtime.md

# SMS
curl -o ~/.claude/skills/africastalking-sms.md \
  https://raw.githubusercontent.com/AI-ML-Community/africastalking-api-skills/main/sms.md

# Voice
curl -o ~/.claude/skills/africastalking-voice.md \
  https://raw.githubusercontent.com/AI-ML-Community/africastalking-api-skills/main/voice.md

# USSD
curl -o ~/.claude/skills/africastalking-ussd.md \
  https://raw.githubusercontent.com/AI-ML-Community/africastalking-api-skills/main/ussd.md
```

Or download all 4 at once:

```sh
for api in airtime sms voice ussd; do
  curl -o ~/.claude/skills/africastalking-${api}.md \
    https://raw.githubusercontent.com/AI-ML-Community/africastalking-api-skills/main/${api}.md
done
```

### 3. Use a skill

In Claude Code, invoke a skill by name:

```
/africastalking-sms
```

Or just ask Claude naturally — if the skill file is in `~/.claude/skills/`, Claude Code will use it when it detects you're working with that API.

---

## For Codex Users

OpenAI Codex does not use the same `.claude/skills/` directory structure. To use these skills with Codex:

1. Open the skill file (e.g. `sms.md`)
2. Copy the contents (everything after the `---` frontmatter)
3. Paste it as a system prompt or at the start of your conversation

---

## For Users Without Claude Code

These skills work as reference prompts for any AI assistant — Claude (web), ChatGPT, DeepSeek, Qwen, Gemini, or any other model.

**How to use:**

1. Open the skill file for the API you need (e.g. [sms.md](sms.md))
2. Copy the full contents
3. Paste it into your AI chat as your first message, then ask your question

The skill file gives the AI the exact endpoint URLs, request formats, response shapes, and error codes it needs to help you correctly — even if the model's training data is outdated.

### Recommended for each AI provider

| Provider | Where to paste |
|----------|---------------|
| Claude (claude.ai) | Start of conversation or Project instructions |
| ChatGPT | Custom instructions or start of conversation |
| DeepSeek | System prompt or first message |
| Qwen | System prompt or first message |
| Gemini | Start of conversation |

---

## Keeping Skills Updated

To update a skill to the latest version, re-run the curl command for that skill:

```sh
curl -o ~/.claude/skills/africastalking-sms.md \
  https://raw.githubusercontent.com/AI-ML-Community/africastalking-api-skills/main/sms.md
```

---

## Contributing

Found an error or want to add a new API? Open a PR or issue.

Africa's Talking APIs covered so far: Airtime, SMS, Voice, USSD.

Not yet covered: Mobile Data, Application (balance/data).(coming soon)
