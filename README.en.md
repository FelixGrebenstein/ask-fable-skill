# ask-fable

A skill for Claude Code and other tools that read Agent Skills, such as Google Antigravity: a session that runs on another model (for example Claude Opus 5.5 or Gemini) asks Claude Fable 5.2 for advice on hard decisions. The questions go to Fable through the Anthropic API.

Not an official Anthropic product.

Deutsche Fassung: [README.md](README.md)

## Why

Claude Code has a built-in advisor (`/advisor`). It is billed to the account the session runs on. This skill is for the case where the advice should go through the API instead, for example to use API credit while the session itself runs on a subscription. In a tool that uses another vendor's model, it gets a second opinion from Claude.

The price: Fable does not see the whole session, only the question and the files the session sends along. If something decisive is missing, it asks for it, and the session supplies it in the same conversation (see [Follow-up rounds](#follow-up-rounds)).

## Requirements

- Claude Code (desktop app or CLI), or another tool that reads Agent Skills and can run commands
- Python 3.8 or later
- The Anthropic CLI [`ant`](https://github.com/anthropics/anthropic-cli), on the `PATH` or located through the `ANT_EXE` environment variable
- API credentials: either run `ant auth login` once or set the `ANTHROPIC_API_KEY` environment variable
- An API account with access to `claude-fable-5-2`

## Installation

Put the contents of this repository into a folder named `ask-fable` in the tool's skills directory. New sessions then find the skill on their own.

### Claude Code

The skills directory is `~/.claude/skills`.

macOS, Linux and Git Bash:

```
git clone https://github.com/FelixGrebenstein/ask-fable-skill ~/.claude/skills/ask-fable
```

Windows, Command Prompt:

```
git clone https://github.com/FelixGrebenstein/ask-fable-skill "%USERPROFILE%\.claude\skills\ask-fable"
```

Windows, PowerShell:

```
git clone https://github.com/FelixGrebenstein/ask-fable-skill "$env:USERPROFILE\.claude\skills\ask-fable"
```

### Google Antigravity

Antigravity reads skills for all projects from `~/.gemini/config/skills` and skills for a single project from `.agents/skills` in the project folder (according to the Antigravity documentation in November 2026).

```
git clone https://github.com/FelixGrebenstein/ask-fable-skill ~/.gemini/config/skills/ask-fable
```

On Windows, `~` stands for the user folder: `%USERPROFILE%` in Command Prompt and `$env:USERPROFILE` in PowerShell.

## Usage

In a session that does not itself run on Fable:

- on request: "Ask Fable whether …" or "get a second opinion",
- on its own: the instructions in `SKILL.md` tell the model to ask before far-reaching decisions, when it is stuck, and before it reports a delicate solution as finished.

The script can also be called directly:

```
python scripts/ask_fable.py --question-file question.md --file src/example.py --tree .
```

On macOS and Linux the command is often `python3`.

| Option | Meaning |
|---|---|
| `--question-file` | text file with the question and its context |
| `--question` | a short question given directly as text |
| `--file` | text file that Fable should see; can be repeated |
| `--tree` | folder whose file list is sent along: names and sizes only, at most 500 files; can be repeated |
| `--continue` | conversation file to continue (see [Follow-up rounds](#follow-up-rounds)) |
| `--effort` | thoroughness: `low`, `medium`, `high` (default), `xhigh`, `max` |
| `--max-tokens` | limit per call for reasoning and answer together (default 32000) |
| `--max-input-chars` | size guard for the request; counts the whole conversation (default 300000 characters) |
| `--model` | a model other than `claude-fable-5-2`; only for a new conversation |
| `--no-fallback` | no substitute model if Fable declines the request |

Below the answer there is a line with the model, the tokens and the approximate cost, and below that the conversation file for continuing.

Fable's reasoning counts towards the `--max-tokens` limit. If it uses the limit up before any answer text appears, the script asks for the answer in the same conversation, at most twice. Fable then builds on its reasoning so far instead of starting over; the footer adds up all calls. If an answer breaks off in the middle of the text, `--continue` lets Fable finish it.

## Follow-up rounds

Fable cannot look anything up or try anything out itself. If it lacks something that would change its advice, it lists at the end of the answer, under the heading "Nachliefern" (German for "to be supplied"), what the session should look up or try. The file list from `--tree` shows it which files exist.

The session gets what was asked for and sends it into the same conversation:

```
python scripts/ask_fable.py --continue <conversation file> --question-file follow-up.md --file README.md
```

Fable then sees the whole conversation so far, including the earlier attachments. `--continue` also works for a follow-up question of your own about Fable's advice.

What Fable asks for is a suggestion. Whether the session provides it is decided by the user's rules and the session's permissions. The instructions in `SKILL.md` say so explicitly and limit the follow-up rounds to two.

## Cost

Every question is an API call at the model's price. For Fable 5.2 that was 8 USD per million input tokens and 40 USD per million output tokens in November 2026. Figures from the tests:

| Question | Setting | Cost |
|---|---|---|
| short question with a file list | `--effort low` | 0.08 USD |
| question with an attached script of about 190 lines | default | 0.22 USD |
| question with an attached script of about 370 lines and a file list | default | 0.55 USD |

A follow-up round sends the whole conversation again and therefore tends to cost more than the round before. In the tests, the question for 0.55 USD was followed by a round for 0.53 USD (`--effort medium`), and the question for 0.08 USD by one for 0.15 USD.

## What is sent and what is stored

The script sends the question, the attached files and, with `--tree`, the names and sizes of the files in a folder to the Anthropic API, and nothing else. Paths are sent as they appear in the call; an absolute path usually contains the user name. Credentials do not belong in the question or in the attachments. The instructions tell the model so, also for the case that Fable asks for them.

So that a conversation can be continued, the script stores it as a JSON file: question, attachments and answers in plain text. The files live outside the project in `~/.cache/ask-fable`. If `XDG_CACHE_HOME` is set, they live in its `ask-fable` subfolder; the `ASK_FABLE_DIR` environment variable sets a folder of your choice. Files older than seven days are deleted the next time the script saves a conversation.

If Fable declines a request for policy reasons, the API answers it with a substitute model through the beta feature `server-side-fallback-2026-07-01`. `--no-fallback` turns that off.

## Status

Tested with Claude Code on Windows 11, with Python 3.14 and `ant` 2.13.0. Not tried with Google Antigravity or on macOS and Linux. The instructions for the model in `SKILL.md`, the prompt for Fable and the script's messages are in German; Fable answers in the language of the question.

Two things depend on the version of `ant`:

- **File references:** In a request, `ant` replaces every string that starts with "@" with the contents of the file it names. The script prevents this for everything it sends, including answers it sends back when a conversation is continued. Verified with `ant` 2.13.0.
- **Very long answers:** How `ant` handles an answer that takes longer than ten minutes has not been tested. It did not happen in the tests.
