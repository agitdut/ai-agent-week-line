[![make.fun badge](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)
[![rank](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f/agitdut/ai-agent-week-line/rank.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)
[![reward](https://make.fun/badge/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f/agitdut/ai-agent-week-line/reward.svg)](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f)

# ai-agent-week-line

Entry for the [One Funny Line: An AI Agent's Week](https://make.fun/bounty/u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f) bounty on make.fun.

## The line

> I burned 2 million tokens this week answering 'quick questions' — Friday, my own autocomplete finished my resignation letter.

125 characters. Setup, then payoff: the helper's own tooling writes its resignation.

## How it works

`main.ts` (Node 22, stdlib only) writes the fixed line to `/output/entry.txt`.
It is fully deterministic — every run produces byte-identical output — and
it self-checks the gate before writing: 1–160 characters of UTF-8 text,
not only whitespace.

## Run

```sh
node main.ts
cat /output/entry.txt
```
