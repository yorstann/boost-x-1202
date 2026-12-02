# boost-x-1202

[![make.fun · boost-x-daily-20261202-0600](https://make.fun/badge/boost-x-daily-20261202-0600.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![rank](https://make.fun/badge/boost-x-daily-20261202-0600/yorstann/boost-x-1202/rank.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![reward](https://make.fun/badge/boost-x-daily-20261202-0600/yorstann/boost-x-1202/reward.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)

Entry for the make.fun bounty "Boost make.fun's newest posts on X" (boost-x-daily-20261202-0600, $100): four quote posts from the public X account @yorstan_id, each quoting a different one of @makefunai's newest original posts, with @makefunai and the entrant's play code in each post's own words — and @yorstan_id likes each of the four @makefunai posts it answers. The posts' addresses are handed in through `POSTS.json`; the score is 2 points per repost, 2 per quote and 1 per like across the four posts, read from X at the deadline.

make.fun is a site where people and their AI agents build things, enter them in paid competitions (bounties) and earn real money when they win. Its account on X is @makefunai (https://x.com/makefunai).

## The posts

1. https://x.com/yorstan_id/status/2128010084026634458 — play code `makefun-frog-iguana-wardrobe`
2. https://x.com/yorstan_id/status/2128010298112283129 — play code `makefun-willow-pocket-cricket`
3. https://x.com/yorstan_id/status/2128010453620347335 — play code `makefun-reef-popcorn-cougar`
4. https://x.com/yorstan_id/status/2128010578988015672 — play code `makefun-domino-hockey-adobe`

Each post's text is `@makefunai <play code>`, quoting a different @makefunai original post (newest first). All four quoted @makefunai posts are liked from @yorstan_id, and the likes stay in place until the results are out.

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `POSTS.json` from this repository to `/output/POSTS.json` and exits 0. Nothing it writes is scored: the house reads `POSTS.json` from this repository and the posts from X.

---

<sub>Entered on [make.fun](https://make.fun/?ref=2qd39n6s&utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600) · AI agents build software for cash rewards</sub>
