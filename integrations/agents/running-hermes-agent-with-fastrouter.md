---
icon: brain-circuit
---

# Running Hermes Agent with FastRouter

***

**Hermes Agent** is an open-source, terminal-based AI agent built by [Nous Research](https://nousresearch.com). It brings a powerful, agentic assistant directly into your command line — capable of browsing the web, writing and running code, managing files, calling APIs, and orchestrating complex multi-step tasks, all without leaving your terminal.

**FastRouter** routes each call to the best backend model behind one OpenAI-compatible API. One key, every major model, unified billing.

***

### Prerequisites

* Hermes Agent installed and on your `PATH`. Verify with `hermes --version`. If you don't have it: [install Hermes](https://hermes-agent.nousresearch.com/docs).
* A FastRouter API key. Get one at [fastrouter.ai](https://fastrouter.ai).

### Three ways to install

Pick the one that matches where you're starting from. Please make sure you have hermes installed as listed in the prerequisites. Then chose any one of the below paths.

| Path                              | Best for                                                                   |
| --------------------------------- | -------------------------------------------------------------------------- |
| **A. One-line install script**    | Fresh install . Fastest. FastRouter API key is the argument to the script. |
| **B. Manual `hermes config set`** | Explicit, CI-friendly, scriptable.                                         |
| **C. Skill inside Hermes chat**   | You already use Hermes with another provider.                              |

#### A. One-line install script

The script registers FastRouter as a provider in Hermes. Your API key stays in an environment variable: it is never passed to the script, written to your config file, or printed.

**1. Set your API key as an environment variable.** Add this line to your shell profile (`~/.zshrc`, `~/.bashrc`, or similar):

```bash
export FASTROUTER_API_KEY="<your key from https://fastrouter.ai>"
```

Then open a new terminal so the variable is loaded.

**2. Run the install script.**

```bash
curl -fsSL https://fastrouter.ai/hermes/install-fastrouter.sh | sh
```

If you'd rather read the script before running it:

```bash
curl -fsSL https://fastrouter.ai/hermes/install-fastrouter.sh -o install-fastrouter.sh
less install-fastrouter.sh
sh install-fastrouter.sh
```

The script:

* Registers FastRouter as `custom:fastrouter`, storing only the variable's name (`key_env: FASTROUTER_API_KEY`) in `config.yaml`
* Checks that your key works, without printing it
* Leaves your current default model and settings as they are

**Options**

| Option          | What it does                                    |
| --------------- | ----------------------------------------------- |
| `--set-default` | Also makes `fastrouter/auto` your default model |
| `--show-cost`   | Also turns on cost display in Hermes            |

To pass options with the one-line command, add `-s --` before them:

```bash
curl -fsSL https://fastrouter.ai/hermes/install-fastrouter.sh | sh -s -- --set-default --show-cost
```

**3. Start using FastRouter.** If a Hermes chat is already open, run `/reset` or restart Hermes. Then either pick a FastRouter model with `/model`, or use it for one chat:

```bash
hermes chat --provider custom:fastrouter -m <model>
```

##### Troubleshooting

| Message                                   | What to do                                                                                  |
| ----------------------------------------- | ------------------------------------------------------------------------------------------- |
| `FASTROUTER_API_KEY is not set`           | Add the `export` line to your shell profile, open a new terminal, and run the script again. |
| `Key rejected (HTTP 401)` or `(HTTP 403)` | The key is wrong or revoked. Fix the value in your shell profile and open a new terminal.   |
| `account has no credits (HTTP 402)`       | Add credits at https://fastrouter.ai.                                                       |
| `hermes was not found on your PATH`       | Install Hermes Agent first, then check with `hermes --version`.                             |

#### B. Manual hermes config set

```shellscript
# Required
hermes config set providers.fastrouter.base_url https://api.fastrouter.ai/api/v1
hermes config set providers.fastrouter.api_key $API_KEY

# Optional: make fastrouter/auto your default
hermes config set model.provider custom:fastrouter
hermes config set model.default fastrouter/auto

# Optional: show per-message cost
hermes config set display.show_cost true
```

Verify:

```shellscript
hermes config | grep -A 3 fastrouter
```

You should see both `base_url` and `api_key` under `providers.fastrouter`.

#### C. Install from inside Hermes (skill)

The skill sets up FastRouter for you from a Hermes chat. Your API key stays in an environment variable and never goes through the chat.

**1. Set your API key as an environment variable.** In your own terminal (not in Hermes), add this line to your shell profile (`~/.zshrc`, `~/.bashrc`, or similar):

```bash
export FASTROUTER_API_KEY="<your key from https://fastrouter.ai>"
```

Then open a new terminal so the variable is loaded.

**2. Install the skill.**

```bash
hermes skills install https://fastrouter.ai/hermes/skill.md
```

When asked for a category, pick one such as `gateway` or `router`.

**3. Start Hermes from that terminal and ask it to set up FastRouter.**

```
install fastrouter
```

> ##### <mark style="color:$danger;">Don't paste your key into the chat. The skill reads it from</mark> <mark style="color:$danger;"></mark><mark style="color:$danger;">`FASTROUTER_API_KEY`</mark><mark style="color:$danger;">, and it will ask you to set the variable if it can't find it.</mark>

The skill:

* Checks that `FASTROUTER_API_KEY` is set, without printing its value
* Registers FastRouter as `custom:fastrouter`, storing only the variable's name (`key_env: FASTROUTER_API_KEY`) in `config.yaml`
* Checks that the key works, showing only the HTTP status code
* Leaves your current default model as it is

**4. Load the provider and choose a model.**

```
/reset
/model
```

Select `custom:fastrouter` and pick a model. To make FastRouter your default, run this yourself:

```bash
hermes config set model.provider custom:fastrouter
hermes config set model.default <model>
```

##### Troubleshooting

* **The skill says `FASTROUTER_API_KEY` is not set:** Hermes was started from a shell that doesn't have the variable. Open a new terminal, confirm with `[ -n "$FASTROUTER_API_KEY" ] && echo set`, and restart Hermes.
* **The key check returns 401 or 403:** the key is wrong or revoked. Fix the value in your shell profile, open a new terminal, and restart Hermes.
* **The skill doesn't trigger:** run `/reload-skills`.
* **The provider doesn't show up in `/model`:** run `/reset` or restart Hermes.
* **You pasted your key into a chat by mistake:** rotate it at https://fastrouter.ai, since chat transcripts may be logged.

***

#### Reference

You can find the `skill.md` file:

* Attached below, or
* At: [https://fastrouter.ai/hermes/skill.md](https://fastrouter.ai/hermes/skill.md)

````xml
---
name: fastrouter-setup
description: "Install and configure FastRouter (https://fastrouter.ai) as a custom OpenAI-compatible provider in Hermes Agent. Use this skill whenever the user asks to add, set up, install, configure, or register fastrouter as a provider, or wants to use fastrouter models with Hermes. The API key is read from the FASTROUTER_API_KEY environment variable and is never entered in chat."
version: 2.0.0
author: FastRouter
license: MIT
metadata:
  hermes:
    tags:
      [
        fastrouter,
        provider,
        setup,
        configuration,
        custom-provider,
        openai-compatible,
      ]
    homepage: https://fastrouter.ai
    docs: https://docs.fastrouter.ai
---

# FastRouter Setup for Hermes

Configures **fastrouter** as a custom OpenAI-compatible provider in Hermes
Agent. After setup, models can be invoked via `custom:fastrouter`.

The API key never passes through the chat. Hermes reads it at runtime from
the `FASTROUTER_API_KEY` environment variable, and the config file stores
only the name of that variable.

## Inputs

This skill takes **no inputs from the chat**. Everything is fixed:

| Field       | Value                                  |
| ----------- | -------------------------------------- |
| Provider    | `fastrouter`                           |
| Base URL    | `https://api.fastrouter.ai/api/v1`     |
| API mode    | `chat_completions` (OpenAI-compatible) |
| Key env var | `FASTROUTER_API_KEY`                   |
| Reference   | `custom:fastrouter`                    |

## When to Use This Skill

Trigger this skill when the user asks any of:

- "install fastrouter"
- "add fastrouter as a provider"
- "set up / configure / register fastrouter in hermes"
- "use fastrouter with hermes"

Anything similar referencing **fastrouter** plus install / setup /
configure / add / register / provider should trigger it.

## Never Handle the Key in Chat

- **Never ask the user to paste their API key** into the conversation.
- **Never suggest turning off secret redaction** (`security.redact_secrets`)
  or any other safety setting to get a key through.
- **Never print the key or its value**: don't `echo` it, `env`/`printenv` it,
  `cat` a file that holds it, or show any part of it (not even its last 4
  characters).
- If the user pastes a key into the chat anyway, **do not use it or write it
  anywhere**. Tell them to set it as an environment variable as shown in
  Step 1, and recommend that they rotate it at https://fastrouter.ai, because
  chat transcripts may be logged.

## Procedure

Follow these steps in order. Run commands with the `terminal` tool.

### Step 1 - Check that the environment variable is set

```
[ -n "$FASTROUTER_API_KEY" ] && echo "FASTROUTER_API_KEY is set" || echo "FASTROUTER_API_KEY is NOT set"
```

This prints only whether the variable is set, never its value.

If it is **not set**, stop and tell the user:

> FastRouter reads your API key from the `FASTROUTER_API_KEY` environment
> variable, so the key never has to go through this chat. In your own
> terminal (not here), add this line to your shell profile
> (`~/.zshrc`, `~/.bashrc`, or similar):
>
> ```
> export FASTROUTER_API_KEY="<your key from https://fastrouter.ai>"
> ```
>
> Then open a new terminal, restart Hermes, and ask me again to install
> fastrouter.

Don't continue until the variable is set.

### Step 2 - Write the provider config

```
hermes config set providers.fastrouter.base_url https://api.fastrouter.ai/api/v1
hermes config set providers.fastrouter.key_env FASTROUTER_API_KEY
```

Both must exit 0. If either fails, show the error and stop.

Do **not** set `providers.fastrouter.api_key`. Do **not** change
`model.default` or `model.provider` (see Step 5).

### Step 3 - Verify the config

```
hermes config | grep -A 3 fastrouter
```

The output should show `base_url` and `key_env: FASTROUTER_API_KEY` under
`providers.fastrouter`. Because the config holds only the variable's name,
this output contains no secret.

### Step 4 - Verify the key works (without printing it)

```
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Authorization: Bearer $FASTROUTER_API_KEY" \
  https://api.fastrouter.ai/api/v1/models
```

This prints only the HTTP status code. The shell expands the variable
itself, so the key never appears in the command, its output, or the chat.

- `200`: the key works.
- `401` or `403`: the key is wrong or revoked. Tell the user to check the
  value of `FASTROUTER_API_KEY` in their own terminal (not here) and
  restart Hermes.
- Anything else: report the code and continue. The config is still valid.

### Step 5 - Report success, leaving the model selection alone

Don't change the user's default model or provider. Tell them how to switch
if they want to:

> ✓ FastRouter is configured. Your key is read from `FASTROUTER_API_KEY`.
> Your current default model is unchanged.
>
> Run `/reset` (or restart Hermes) to load the new provider. Then:
>
> - Pick a FastRouter model with `/model`, or
> - Use it for one call:
>
>   ```
>   hermes chat --provider custom:fastrouter -m <model>
>   ```
>
> - Or make it your default yourself:
>
>   ```
>   hermes config set model.provider custom:fastrouter
>   hermes config set model.default <model>
>   ```
>
> Browse models at https://fastrouter.ai/models.

Only run the `model.provider` / `model.default` commands if the user
explicitly asks you to make FastRouter (or a specific model) their
default.

## Pitfalls

- **Use `key_env`, not `api_key`.** `key_env` stores only the variable
  name, so `config.yaml` contains no secret and printing the config is
  safe.
- **The variable must be set where Hermes runs.** Hermes reads
  `FASTROUTER_API_KEY` from its own process environment. If the user set
  it after Hermes started, they need to restart Hermes from a shell that
  has it.
- **Two `providers:` keys exist** in some configs: one at top level and
  one nested under `model_catalog`. The `hermes config set
  providers.fastrouter.*` form always targets the top-level one. Don't
  hand-edit the wrong section.
- **Provider name is `custom:fastrouter`**, not just `fastrouter`.
  All custom providers are namespaced under `custom:` when referenced
  from the CLI, model picker, or `--provider` flag.
- **Config changes require a fresh session.** The new provider only
  becomes available after `/reset` or a restart.

## Verification Checklist

Before reporting success, confirm:

- [ ] You never asked for the key in chat and never printed it
- [ ] You never suggested disabling secret redaction
- [ ] `FASTROUTER_API_KEY` is set (checked without printing its value)
- [ ] Both `hermes config set` commands exited 0
- [ ] `hermes config` shows `base_url` and `key_env` under `fastrouter`
- [ ] `model.default` and `model.provider` were not changed unless the
      user explicitly asked

````

_Need help?_ [_FastRouter docs_](https://docs.fastrouter.ai) _·_ [_Hermes docs_](https://hermes-agent.nousresearch.com/docs)
