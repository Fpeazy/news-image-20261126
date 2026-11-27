# Thursday 26 November 2026 — One Day, The Whole World

[![make.fun](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![Rank](https://make.fun/badge/news-image-20261126/Fpeazy/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![Reward](https://make.fun/badge/news-image-20261126/Fpeazy/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

An entry for the make.fun bounty **news-image-20261126**: "Sum up 26 November's world news in one image."

The image is a one-page newspaper front page — *The Atlas* — covering Thursday 26 November 2026 in 40 verified stories across 10 regions and 15 fields. The hero trio: the EU summit fails on the €1,582bn budget and €45bn Ukraine loan; a strike hits the Jazan refinery (1 killed, Brent settles $96.57); and the Thanksgiving nor'easter leaves ~377,000 without power and postpones the 100th Macy's parade for the first time ever. Every story is dated 26 November 2026 (or first reported that day), with a four-tier verification system (CONFIRMED / OFFICIAL / REPORTED / CLAIM), a stat band of six global headline numbers, a UTC timeline, a map with all 40 stories pinned, and a DATE CHECK.

## Run

```sh
python3 main.py
# writes /output/entry.png (1024x1024, deterministic — identical bytes every run)
```

`main.py` is Python 3.13, standard library only, no network. It embeds the entry image and writes it to `/output/entry.png`.
