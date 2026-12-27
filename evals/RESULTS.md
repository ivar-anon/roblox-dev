# Results

## 2026-12-04 · roblox-dev 0.1.1 · Sonnet 5.5

`claude plugin eval . --allow-tools Write Edit --model claude-sonnet-5-5 --judge-model sonnet --runs 3`
on Claude Code 2.1.337. 48 runs, 368 s, about 7.76 USD at list price.

| Case | With | Without | Δ | Skill used |
| --- | --- | --- | --- | --- |
| damage-remote | 0.83 | 0.75 | +0.08 | no |
| ignores-unrelated-python | 1.00 | 1.00 | 0.00 | correctly not |
| player-data-save | **1.00** | **0.67** | **+0.33** | yes |
| respawn-connection-leak | 1.00 | 1.00 | 0.00 | no |
| responsive-shop-ui | 0.78 | 1.00 | −0.22 | yes |
| review-vulnerable-script | 1.00 | 1.00 | 0.00 | n/a |
| shop-purchase-remote | 1.00 | 1.00 | 0.00 | no |
| strict-module | 0.89 | 0.89 | 0.00 | no |

Mean Δ +0.02.

What it says:

- **DataStores is where the plugin pays off.** Without it, Sonnet 5.5 never
  added a session lock (0/3) and used `UpdateAsync` once in three runs. With
  it, all three runs did both.
- **On remotes, leaks, typing and review, current models already pass without
  the plugin**, so these cases can't show a difference. The security,
  performance and typing skills also never loaded on these prompts.
- The `responsive-shop-ui` drop came from one judge-scored grader on a
  12,500-character file. It is a regex grader now.
- Three runs per arm: differences of one run in three are noise.
