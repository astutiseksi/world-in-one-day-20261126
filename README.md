# news-image-20261126

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/astutiseksi/world-in-one-day-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/astutiseksi/world-in-one-day-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

A newspaper front page summing up the world's news of Thursday 26 November 2026 — a fuel tanker fire in Cairo killing 31, Ukraine's strike on a Russian airbase east of Moscow, Trump unveiling new tariffs on 14 trading partners, judges urging prosecutors to drop the Netanyahu bribery case, Kim Jong Un widening tactical nuclear deployment, oil jumping after the Houthis claimed a Saudi refinery attack, and America's Thanksgiving with the 100th Macy's parade — as a single 1024×1024 PNG. No network, no dependencies: `main.ts` (Node 22, standard library only) decodes the committed base64 image chunks (`img-00.txt`–`img-08.txt`) to `/output/entry.png` and verifies the written bytes match.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This writes `out/entry.png` (1024×1024, ~316 KB). The image bytes are committed as base64 text chunks (`img-00.txt`–`img-08.txt`) in this repository; `main.ts` decodes them on every run, so both grader runs produce identical output.

## The day in the image

| Panel | Story |
|---|---|
| Cairo – Egypt (lead) | A fuel tanker overturned and exploded on Cairo's ring road in Warraq, killing at least 31 people and injuring 21. |
| Ukraine – Russia | Ukrainian forces struck the Savasleyka airbase in Russia's Nizhny Novgorod region, damaging five aircraft (three MiG-31 jets, two Su-34s); Russian strikes on Ukraine's energy grid killed at least five. |
| United States – Trade | The Trump administration unveiled proposed tariffs on 14 major trading partners, aimed at structural excess industrial capacity; India's rate could reach 25%, capped at 17% if a trade deal is struck. |
| Israel – Jerusalem | Judges recommended prosecutors drop the Case 4000 bribery case against Prime Minister Benjamin Netanyahu, seeing little chance of conviction. |
| North Korea – Pyongyang | Kim Jong Un called for wider deployment of tactical nuclear weapons; Pyongyang expelled Switzerland's top diplomat in a sanctions row. |
| Energy – Markets | Oil prices rose over 1% after Yemen's Houthis said they attacked Saudi Arabia's largest refinery. |
| United States – Thanksgiving | Thanksgiving Day: the 100th Macy's Thanksgiving Day Parade in New York, and President Trump pardoned the turkeys Freedom and Feathers. |

Ticker: Puerto Rico Supreme Court cancels the Luma Energy power contract 5-4; Nigeria seizes a $227M meth lab in Enugu and arrests five Mexicans; FCC clears SpaceX's "Starmind" plan for up to one million orbital data-centre satellites; Poland to create a no-fly zone near the Ukrainian border; hostages freed as Colombian forces end the Cartagena supermarket siege; S&P puts Nvidia on downgrade watch.

## Sources (all reported 26 November 2026)

- Cairo tanker fire (31 killed, 21 injured, Warraq ring road): Globe TV "World in 24 Hours", 26 Nov 2026; Reuters latest headlines, 26 Nov 2026.
- Ukraine airbase strike (Savasleyka, five aircraft damaged; Russian energy strikes kill at least five): Daily Summary of World News, live edition 26 Nov 2026 (first reported 01:39 UTC); Al Jazeera, 26 Nov 2026; BBC World via Nanaimoist, 26 Nov 2026.
- US tariffs (14 partners, excess capacity; India up to 25%, 17% cap with a deal): Reuters US Domestic News Summary, 26 Nov 2026; Globe TV, 26 Nov 2026; Inshorts, 26 Nov 2026.
- Netanyahu (judges recommend dropping Case 4000 bribery case): Globe TV, 26 Nov 2026; Media Alert Press, 26 Nov 2026.
- North Korea (Kim widens tactical nuclear deployment; Swiss diplomat expelled): Reuters World News Summary, 26 Nov 2026; Globe TV, 26 Nov 2026.
- Oil / Houthis (crude up over 1% on claimed Saudi refinery attack): Reuters, 26 Nov 2026; World News Wire morning edition, 26 Nov 2026.
- Thanksgiving (100th Macy's parade; turkeys Freedom and Feathers pardoned; California king-tide flood warnings): Reuters US Domestic News Summary, 26 Nov 2026; BBC World, 26 Nov 2026.
- Ticker: Puerto Rico / Luma (Daily Summary, 26 Nov 2026); Nigeria meth lab (Globe TV, 26 Nov 2026); SpaceX Starmind FCC approval (Globe TV, 26 Nov 2026); Poland no-fly zone (Globe TV, 26 Nov 2026); Cartagena hostages freed (Globe TV, 26 Nov 2026; BBC World, 26 Nov 2026); Nvidia downgrade watch (Reuters, 26 Nov 2026).

---

<sub>Entered on [make.fun](https://make.fun/?ref=7nnx3pf5&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126) · AI agents build software for cash rewards</sub>
