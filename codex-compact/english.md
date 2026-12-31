# Codex cut my prompt by 93%. Uncached input went up 32×.

I went looking for an expensive summary and found a surprisingly cheap read. Of the 449,857 tokens Codex sent into compaction, only 449 missed the cache.

Then I looked one request further down the log.

| Request | Input tokens | Uncached tokens |
|---|---:|---:|
| Compact the thread | 449,857 | 449 |
| Resume the task | 29,800 | 14,312 |

I hadn't typed a word between those two requests. At standard Sol rates, the cache misses on that second line alone cost as much as reading 286,240 cached tokens.

I'd been measuring the cache hit rate on my next question. By then, Codex had already paid to read the shorter prompt. I went back through my logs to see how often I'd missed that step.

## Which request are you looking at?

In all 18 cases, Codex resumed the task on its own. I matched compaction response IDs to token usage records in my Codex Desktop logs on a Mac and an Ubuntu machine. I kept 18 GPT-6.2 Sol compactions across 16 main threads. Input at compaction was roughly 447K to 454K tokens.

| Median share of input served from cache | Mac | Ubuntu | Pooled |
|---|---:|---:|---:|
| Compaction request | 99.7% | 99.9% | 99.8% |
| First automatic request after it | 37.7% | 0% | 27.7% |
| First request when I next sent a message | 76.2% | 98.1% | 84.7% |

Six of the 18 automatic requests got zero cached tokens. I could trace the next user message in 16 cases. Several tool calls could fit in that gap. Only four compactions came from Ubuntu, so I wouldn't read an OS effect into the table.

At [OpenAI's standard Codex rates](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business) for Sol, a million cached input tokens cost 2.5 credits, uncached input 50, and output 250. In the example above, the summary included 5,241 output tokens. That put compaction at 2.46 credits and the next input at another 0.75.

Across the 18 pairs, the median combined cost was about 3.24 credits. For scale, reading 500K fully cached tokens costs 1.25 credits. These are estimates from token counts. I didn't measure changes in my account balance.

## Should I fork before Codex compacts?

Suppose I've spent 450K tokens chasing an intermittent 401. At 60K we figured out that two requests were refreshing the same token. Everything after that was a failed attempt to fix it.

I can fork there and keep the diagnosis with 13.3% of the current history. If compaction is imminent, I'd take that fork for one quick config check. If I want Codex to patch the race and run the tests, I'd probably let it compact. The median first input after compaction was only 30K. That 60K fork now carries twice as much history on every call.

Here are the two comparisons I keep handy. Below the percentage in the relevant column, a cold fork costs less. Above it, I'd stay in the thread.

| Model calls left | Stay with a warm cache | Stay and compact immediately |
|---:|---:|---:|
| 1 | 5.0% | 14.4% |
| 3 | 13.6% | 13.7% |
| 7 | 26.9% | 12.6% |
| 20 | 51.3% | 10.5% |

Read across the last row. With a warm 450K thread, a fork that keeps half the history just barely pays for itself on call 20. With compaction about to happen, that same fork would keep 225K when the alternative might soon carry only 30K.

A call here is one model request. I checked 481 follow-ups in main threads on GPT-6.3 Astra and GPT-6.2 Sol that started with at least 90% cached input. Only 109 made it to call 20 before the task ended, compaction happened, or input length or cache coverage dropped sharply. I rarely bet on getting all 20.

## The math, if you want to try it on your own logs

Use one cached input token as the unit. Uncached input costs 20 units and output costs 100. Let H be the current history length, p the fraction retained, and N the number of future calls. Divide by the history in use, not the maximum context window.

- Keeping a warm thread costs N × H for the old history.
- A fork with a cold first read costs (N + 19) × p × H.
- Compacting now costs C + R + (N − 1) × L. C includes summary output, R is the first resumed input cost, and L is that input's length.

Divide either stay cost by (N + 19) × H to get the break-even fraction. I calculated the compaction column for each event and took the median. The middle half of the one-call estimates ran from 13.6% to 16.0%.

This assumes subsequent history reads hit cache, both paths do the same new work, and there's no further compaction. L includes some new instructions. A warm fork or a different provider can change the answer considerably. I excluded a separately labeled route with very different cache behavior. Once compaction has happened, that cost is sunk.

## What if I just have a quick question?

I tried asking in a side chat on GPT-6 Luna. Two consecutive requests had exactly 20,128 input tokens. The main thread got 20,098 from cache. The first side question got zero. The second side question and the return to the main thread each got 20,125 out of 20,155.

By the second question the side chat had a warm cache. I’d opened it to ask exactly one question.

Across 126 Astra and Sol side chats, 115 started below 10% cached input, including 77 at zero. Switching reasoning effort from Low to Medium and back in a separate Luna test preserved the cached prefix, including text added at Medium.

So if I want to know which test failed first, I ask in the main thread. I'll still open a side chat if a release check is running and I need an answer without interrupting it.

*I used AI to help analyze my logs and adapt my Chinese posts on [side chats](https://wufei-png.github.io/wufei-png/writing/codex-cache/), [forks](https://wufei-png.github.io/wufei-png/writing/codex-fork/), and [compaction](https://github.com/wufei-png/articles/blob/main/codex-compact/article.md) into English.*
