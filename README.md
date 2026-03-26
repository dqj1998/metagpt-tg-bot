# metagpt-orchestrator

Telegram-driven orchestrator for running a gated MetaGPT workflow.

## What It Does

This project wraps MetaGPT in a Telegram interface and adds manual approval checkpoints:

1. A user sends a requirement in Telegram.
2. The bot generates a PRD and waits for approval.
3. The bot generates a system design and waits for approval.
4. The bot generates code, performs a lightweight syntax check, creates a Gitea repository, and pushes the result.

This gives you a simple human-in-the-loop orchestration layer instead of letting the full software generation flow run without review.

## Files

- `main.py`: primary entrypoint for starting the orchestrator.
- `telegram_adapter.py`: Telegram handlers, authorization, task scheduling, and application startup.
- `orchestrator.py`: MetaGPT workflow state machine, staged generation flow, syntax checks, and Gitea publishing.
- `notifier.py`: small helper for sending a Telegram message from the command line.
- `.env.example`: environment variable template for Telegram and Gitea.
- `config2.example.yaml`: sanitized MetaGPT LLM configuration example.
- `requirements.txt`: Python dependencies for the bot layer.

## Requirements

- Python 3.11 or newer recommended.
- A working MetaGPT installation.
- A Telegram bot token.
- A Gitea instance with an API token and SSH access.

## Setup

Repository clone:

```bash
git clone https://github.com/dqj1998/metagpt-orchestrator.git
cd metagpt-orchestrator
```

If you already renamed your local checkout, the working directory should now be `metagpt-orchestrator`.

1. Create a virtual environment and install the dependencies:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Install MetaGPT separately.

   If you are using the local clone in the same workspace, one practical option is:

   ```bash
   pip install -e ../d-MetaGPT
   ```

3. Create your environment file:

   ```bash
   cp .env.example .env
   ```

4. Fill in the required values in `.env`.

5. Prepare your MetaGPT config.

   You can use `config2.example.yaml` as a starting point and place the final config where your MetaGPT installation expects it.

## Environment Variables

- `TELEGRAM_BOT_TOKEN`: Telegram bot token from BotFather.
- `TELEGRAM_CHAT_ID`: default Telegram chat used by `notifier.py`.
- `ALLOWED_TELEGRAM_USER_IDS`: comma-separated Telegram user IDs allowed to talk to the bot. Leave empty to allow all users.
- `GITEA_DOMAIN`: Gitea domain name without protocol.
- `GITEA_TOKEN`: Gitea personal access token with repository creation permissions.
- `GITEA_USER`: Gitea username that owns the created repositories.

## Running The Bot

```bash
python main.py
```

## Telegram Commands

- Send a plain text message to start a new project request.
- `/approve`: approve the current PRD or system design and move to the next stage.
- `/modify <feedback>`: regenerate the current stage with your feedback.
- `/status`: show the current workflow state.
- `/cancel`: reset the bot to idle state.

## Notes

- The bot stores generated MetaGPT output under `workspace/`, which is ignored by git.
- The syntax check is intentionally lightweight. It validates Python and JavaScript-family files that Node can parse directly.
- This repository does not store secrets. The sample MetaGPT config has been sanitized.
