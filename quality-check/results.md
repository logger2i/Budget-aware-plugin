# Quality check results

16 December 2026, Claude Code 2.1.346, sessions on Sonnet 5.5, Superpowers 7.1.0 on both sides. Tokens include re-reads and all agents. "Weighted" is Claude Code's own cost figure in US dollars, which counts re-reads at their lower rate.

## First round: all three tasks

| Task | Side | Checklist | Tokens | Weighted | Agent model |
|---|---|---|---|---|---|
| lookup | without | pass | 219,279 | 0.321 | Sonnet |
| lookup | with | pass | 215,183 | 0.219 | Haiku |
| change | without | pass | 316,949 | 0.276 | no agent |
| change | with | pass | 253,084 | 0.264 | no agent |
| review | without | pass | 488,271 | 0.410 | Sonnet |
| review | with | pass | 695,206 | 0.717 | Opus |

In total the plugin side used 14% more tokens, and its weighted cost was 19% higher. The likely cause of the higher cost is the plugin's own instruction to keep the strongest model for reviews, which sent a small review to Opus. The difference in tokens is within the normal variation seen in the second round. The instruction now reserves the strongest model for design work and the final review of a whole change.

## Second round: the review again, after that fix

| Run | Side | Checklist | Tokens | Weighted | Agent model |
|---|---|---|---|---|---|
| 2 | without | pass | 888,005 | 0.341 | Sonnet |
| 2 | with | pass | 319,065 | 0.238 | Sonnet |
| 3 | without | pass | 395,250 | 0.226 | Sonnet |
| 3 | with | pass | 619,657 | 0.320 | Sonnet |

## What this shows

- Every run passed its checklist, so there is no sign of lost quality. Ten small runs can't prove there is none.
- Using Haiku for the lookup cut its weighted cost by about a third, in one run.
- Identical reviews ranged from 395,250 to 888,005 tokens without the plugin. That is too much variation to claim an overall saving from this sample.
- No run came near its budget, so budgets and warnings played no part here. They were tested separately.

## Forced warning

With the small budget set to 60,000, the first agent took the notice for file content and ignored it. Agents are now told at the start that these notices are genuine. After that, three of three agents stopped and reported what was left, and the main conversation had them finish the work.

## Third round: all three tasks again, 24 December 2026

Run after the savings recap was added (`ec71f5e`), which changed `messages.py`, `settings.py` and `usage.py`. Claude Code 2.1.358, sessions on Sonnet 5.6, Superpowers 7.1.0 on both sides. Run in a cloud session on Linux, not on the Mac, so both sides also loaded that session's other plugins. One run of each.

| Task | Side | Checklist | Tokens | Weighted | Agent model |
|---|---|---|---|---|---|
| lookup | without | pass | 188,016 | 0.186 | Sonnet |
| lookup | with | pass | 159,157 | 0.092 | Haiku |
| change | without | pass | 237,159 | 0.154 | no agent |
| change | with | pass | 238,214 | 0.152 | no agent |
| review | without | pass | 373,233 | 0.241 | Sonnet |
| review | with | pass | 265,923 | 0.214 | Sonnet |

- Every run passed its checklist again. Both change runs added two tests (5 pass) and one usage line to the fixture's README, and touched nothing else.
- In total the plugin side used 17% fewer tokens and its weighted cost was 21% lower. With one run of each and the variation seen in the second round, that is not proof of a saving.
- The lookup again went to Haiku on the plugin side, at half the weighted cost. The review stayed on Sonnet, as the changed instruction intends.
- Both receipts arrived in the final answer, with the budget the main conversation chose (small for the lookup, medium for the review). No run came near its budget.
- The review without the plugin also reported the 999-page cap, as minor. Neither review invented a bug.
- Some agents were refused a shell command outside the allowed list (one in the lookup without the plugin, three and five in the two reviews). No checklist item depended on them.
