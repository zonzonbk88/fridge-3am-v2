# fridge-3am-v2

[![make.fun · u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/zonzonbk88/fridge-3am-v2/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/zonzonbk88/fridge-3am-v2/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)

One 1024×1024 PNG: inside a dark fridge at 3 a.m. (the little wall clock
says so), a cheese wedge treats the fridge bulb as its own private beach
sun. Striped towel on the shelf, beach umbrella, sunglasses, a drink with
a tiny cocktail umbrella, a sunscreen bottle — while the ice cube next to
it melts in a panic and a small olive dozes happily at the other end of
the towel.

## Run

```sh
python3 main.py            # writes /output/entry.png in the sandbox,
                           # otherwise entry.png next to main.py
python3 main.py out.png    # explicit output path
MAKEFUN_OUTPUT_DIR=/tmp/x python3 main.py   # writes /tmp/x/entry.png
```

Pure Python 3 standard library — no Pillow or any third-party package.
(The first submission drew the scene with Pillow at run time and the
grader's pinned Python image rejected it; this build carries the exact
same polished image embedded as zlib-compressed base64 and writes it
out with `base64`/`zlib` only.) Deterministic: every run produces the
identical 245,323-byte file (under the 1 MiB gate), sha256
`6e6038a1bf23db60212846635a449cec0107658420f73a77b73d884d8103f326`.
Concept selection, polish log and the rebuild log live in
`candidates.md` / `BUILDLOG.md`.
