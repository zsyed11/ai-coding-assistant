# AI Coding Assistant Setup

A configuration that connects Claude Code to Nemotron 3 Super through OpenRouter, set up in my development environment using a custom PowerShell profile.

## What this does

- Runs Anthropic's command-line coding tool, Claude Code, on Nemotron 3 Super by sending requests through OpenRouter rather than Anthropic's API
- Uses a PowerShell profile script to load the settings in each new terminal, so the assistant is ready without manual setup
- Helps me day to day with coding, debugging, and learning as I work through CS50x and other personal projects

## Why I built this

I wanted to learn firsthand how modern AI coding tools fit together instead of treating them as a black box. Setting this up taught me about routing, configuration, and the tradeoffs of pairing a command-line tool with a different model. It also gave me a more realistic sense of what these tools do well and where they fall short, which shapes my view that AI should be a tool, not a crutch.

## Setup overview

1. Created an OpenRouter account and API key
2. Edited my PowerShell profile ($PROFILE) to set the required environment variables at startup
3. Installed Claude Code and pointed it to OpenRouter in place of the default Anthropic endpoint
4. Tested the full setup on everyday coding tasks

## Notes

I made this as a personal learning project, and it isn't meant for production use. API keys, tokens, and other private settings are deliberately left out of this repo.


Set up with help from online tutorials.
