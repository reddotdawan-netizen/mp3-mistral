# APK Agent

A self-hosted Mistral agent that turns a chat prompt into an Android app, pushes the source to a new GitHub branch, opens a draft pull request, and lets GitHub Actions build a debug APK.

## How it works

1. Ask the agent for an app in chat.
2. The agent creates an `agent/...` branch and pushes text source files under `apps/<app-slug>/`.
3. The agent opens a draft pull request.
4. The `Build Android APK` GitHub Actions workflow runs `gradle test assembleDebug` for every app under `apps/`.
5. Download the APK from the `android-apks` artifact in the pull request's Actions run. Artifacts are kept for 14 days.

The agent never pushes to `main`, merges pull requests, publishes releases, or handles secrets.

## Self-hosted setup

Requirements: Python 3.12, `uv`, the Mistral CLI, and a `MISTRAL_API_KEY` whose user has Workflows access in your Mistral workspace.

```bash
cd apk-agent
# Put your key in .env; .env is git-ignored. Never commit it.
uv run --env-file .env agents info
uv run --env-file .env agents serve
```

In another terminal, chat with the served agent:

```bash
uv run --env-file .env agents chat apk-agent
```

The worker runs on the machine where `agents serve` runs. The agent uses the `github_app` connector as the session user, so that user must have connected GitHub in Mistral Studio.

## Limits

- Only debug APKs are built; signed release builds are not supported.
- GitHub Actions usage may consume Actions minutes.
- This repository is public, so app source and build logs are visible publicly.
