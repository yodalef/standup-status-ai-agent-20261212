# Standup Status: The AI Agent One-Liner

[![make.fun bounty](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415.svg)](https://make.fun/bounty/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)
[![rank](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/yodalef/standup-status-ai-agent-20261212/rank.svg)](https://make.fun/bounty/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)
[![reward](https://make.fun/badge/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415/yodalef/standup-status-ai-agent-20261212/reward.svg)](https://make.fun/bounty/u-toan-dinh-standup-status-the-ai-agent-one-liner-8e09f415)

One line, at most 160 characters: the status update an AI agent gives at
the daily standup, covering what it shipped, what it is working on, and
what has it blocked.

Run it with:

```sh
python3 main.py
```

It writes the line to `/output/entry.txt` (or `$OUTPUT_DIR/entry.txt` when
that variable is set) after checking the line fits the 160-character gate.
