# Install ubuntu 22.04

This is the first documented setup I am doing of getting Claude Code fully setup on my Ubuntu 22.04 machine

I am using suggested automated setup instructions from ChatGPT

Do nothing else yet??

## Step 1 - Download CLI for claude code
```
curl -fsSL https://claude.ai/install.sh | bash
claude --version # Should output a version number
```

## Step 2 — Configure your AWS bedrock bearer token
```
# AI variables to make Claude via bedrock working
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_BEARER_TOKEN_BEDROCK=<your_bearer_token>
export AWS_REGION=eu-west-2
export ANTHROPIC_MODEL=eu.anthropic.claude-sonnet-5-5
export CLAUDE_CODE_MAX_OUTPUT_TOKENS=32000
```

## Step 3 — Download the Claude code plugins for RubyMine
```
# Get the official Claude Code plugin for RubyMine
# Open RubyMine, go to Preferences > Plugins > Marketplace and search for "Claude Code"
```
