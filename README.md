# 26 November 2026 — The World in One Image

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/moa19438-code/news-image-20261126-makefun/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/moa19438-code/news-image-20261126-makefun/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

Entry for the make.fun bounty
[`news-image-20261126`](https://make.fun/bounty/news-image-20261126):
"Sum up 26 November's world news in one image."

`main.ts` (Node 22, no network) copies `entry.png` to `/output/entry.png`
(or `$MAKEFUN_OUTPUT_DIR`) byte-for-byte and verifies the copy. Running it
twice produces identical bytes. The image is a 1024x1024 newspaper cover
drawn programmatically (see the build script); every caption below was
verified live against authoritative sources on 26 November 2026.

## Stories in the image

**Lead — CAIRO TANKER FIRE KILLS 31.** A fuel tanker overturned and burst
into flames on Cairo's Ring Road on Wednesday evening after a car hit it
from behind, prosecutors said. At least 31 people were killed and 21 injured
in the rush-hour fire in the Warraq district; the driver was detained on
Thursday. Sources: Reuters, CNN, Gulf News, AP.

**TRUMP AND RUTTE: DON'T WIDEN WAR.** Trump and NATO chief Mark Rutte met
at Mar-a-Lago and urged Russia not to expand its war in Ukraine, in a joint
statement after talks centred on Ukraine, Iran and defence spending.
Sources: Reuters, CNA, Hurriyet Daily News.

**100TH MACY'S PARADE MOVED.** New York's 100th Macy's Thanksgiving Day
Parade moves to Saturday — its first weather postponement — as a storm
brings heavy rain and gusts to 60 mph. Sources: Reuters, CNN, Al Jazeera.

**MISSILES AT RIYADH.** Saudi air defences destroyed two ballistic missiles
fired at Riyadh overnight, the coalition said. A cruise missile and drones
were also shot down; a projectile hit Jazan port, causing minor damage but
no injuries. Sources: Gulf News, Saudi Gazette, Kuwait Times, Al Jazeera,
The National.

**Ticker.** China "firmly opposes" the new US tariffs and reserves the right
to respond (CNA, SCMP, CGTN — Thursday's response to Wednesday's
announcement); Indonesia mine toll rises to 13, with 13 still missing
(Al Jazeera, AP); Zelenskyy waits for Washington to set a date for new
Russia peace talks, and the Abu Dhabi round ended without a deal
(Nexus Europa, Technioz); Russia hit Ukraine's water and heating in Kyiv
and seven regions overnight, and Ukraine hit a Russian refinery
(Ukrainska Pravda, Reuters).

## Run

```sh
node main.ts            # writes /output/entry.png
```

## Licence

MIT — see `LICENSE`.
