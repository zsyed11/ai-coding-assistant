# AI Coding Assistant Setup

A personal setup that routes Claude Code through OpenRouter to run on Llama 3.3 70B, configured as a persistent tool in my development environment via a custom PowerShell profile.

## What this does

- Connects Claude Code (Anthropic's coding CLI) to Llama 3.3 70B through OpenRouter instead of Anthropic's own API
- Loads automatically on every new terminal session via a PowerShell profile script, so the assistant is available without any manual setup each time
- Used as a daily tool for coding help, debugging, and learning while working through CS50x and other personal projects

## Why I built this

I wanted hands-on experience with how modern AI coding tools are actually wired together. Not just using them as a black box, but understanding the routing, configuration, and tradeoffs involved in connecting a CLI tool to a different underlying model. It's also given me a much more grounded view of what these tools can and can't do well, which shapes how I think about AI being used as a tool versus a crutch.

## Setup overview

1. OpenRouter account configured with an API key
2. PowerShell profile ($PROFILE) updated to set the necessary environment variables on shell startup
3. Claude Code CLI installed and pointed at the OpenRouter endpoint instead of the default Anthropic API endpoint
4. Verified working end-to-end for everyday coding tasks

## Notes

This is a personal learning project, not a production tool. Configuration details (API keys, tokens) are intentionally excluded from this repo.
