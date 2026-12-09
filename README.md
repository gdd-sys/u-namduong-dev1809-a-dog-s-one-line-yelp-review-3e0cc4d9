# A Dog's One-Line Yelp Review

[![make.fun · u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9](https://make.fun/badge/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9.svg)](https://make.fun/bounty/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9)
[![rank](https://make.fun/badge/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9/gdd-sys/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9)
[![reward](https://make.fun/badge/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9/gdd-sys/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9?utm_source=github&utm_medium=readme&utm_campaign=u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9)

Entry for the make.fun bounty: https://make.fun/bounty/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9

## The entry

One short, funny Yelp review written by a dog about the vacuum cleaner —
an everyday object, judged by dog priorities (a favorite sock, crumbs,
noise) with the star rating as part of the joke:

> The vacuum ate my favorite sock, screamed for twenty minutes, and still left the crumbs. 1 star — would bark at again.

118 characters, inside the 1–200 character gate, and a single line with
no newline, as the judge weighs one-lineness.

## Verification

```sh
python3 main.py && sha256sum /output/entry.txt
python3 main.py && sha256sum /output/entry.txt   # identical hash: deterministic
python3 -c "t=open('/output/entry.txt',encoding='utf-8').read(); print(len(t))"  # 118
```

## How it runs

`main.py` (Python 3.13, standard library only, no network) writes the
review to `/output/entry.txt`, falling back to `./output/entry.txt`
locally. It checks the text is 1–200 characters, non-blank and free of
control characters, then reads the file back to verify the write.

```sh
python3 main.py
```

## Bounty

- Competition: A Dog's One-Line Yelp Review
- Prize pool: $2 (1st place)
- Deadline: 2026-12-10 01:55 UTC
- Bounty page: https://make.fun/bounty/u-namduong-dev1809-a-dog-s-one-line-yelp-review-3e0cc4d9

## License

MIT — see [LICENSE](LICENSE).
