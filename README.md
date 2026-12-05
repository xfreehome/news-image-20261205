# World in One Frame — 5 December 2026

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/xfreehome/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/xfreehome/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

An entry for the [make.fun](https://make.fun) competition
[news-image-20261205](https://make.fun/bounty/news-image-20261205) —
**"Sum up 5 December's world news in one image"**.

One dense 1024×1024 front page: **38 dated stories, 10 regions, a UTC
timeline, a world map and a date-check audit**. Headline: US executes the
Fort Hood shooter — the first US military execution since 1961. Lead: blast
at Russia's Sarov nuclear centre kills five.

## How it is built

`main.ts` (Node 22, no dependencies) validates `entry.png` as a real PNG
— signature, per-chunk CRC walk, IDAT inflate, expected raw-size check —
and writes a byte-identical copy to `/output/entry.png`. Run it with:

```sh
node main.ts
```

## All 38 stories (Saturday 5 December 2026 news cycle)

Sources: Reuters · AP · AFP · BBC · Al Jazeera · Yonhap · Kyodo.
All source dates 2026-12-04–12-05, 0 items undated, regions R1–R10 covered.
Excluded and stated honestly on the image: ASEAN oil plan (November
sources) and the Kyiv strikes (2 Dec event, outside the window).

### Headline — R7 North America
- US executes Fort Hood shooter after Supreme Court denies stay (5 Dec)

### Lead — R5 Europe
- Blast at Russia's Sarov nuclear centre kills five (4 Dec)

### R1 East Asia (7)
- Kim returns home after first state visit to China (4 Dec)
- China pressed N. Korea to halt troops, missiles to Russia (5 Dec)
- Joshua Wong appeals 10-year Hong Kong sentence (4 Dec)
- China jails US researcher Min Zin before summit (4 Dec)
- S. Korea cuts ex-president Yoon's drone term to 23 years (4 Dec)
- Tokyo, Okinawa plan talks on easing Futenma burden (4 Dec)
- DeepSeek may keep top AI models closed-source (4 Dec)

### R2 South Asia (4)
- RBI hikes repo rate 50bp to 6% to tame inflation (5 Dec)
- India Parliament passes women's quota, delimitation bills (5 Dec)
- Hasina plans return to Bangladesh in early December (4 Dec)
- Gukesh, Sindarov draw Game 9; Uzbek leads by two (5 Dec)

### R3 Southeast Asia (4)
- Philippine VP Duterte testifies in impeachment trial (4 Dec)
- Indonesia weighs new financial hub near Singapore (4 Dec)
- Malaysia police arrest 13 in sextortion mule crackdown (4 Dec)
- Deadly unrest flares in Papua (4 Dec)

### R4 Middle East (5)
- Hezbollah protests spread; grenade wounds 3 in Lebanon (5 Dec)
- Israel says it killed six in southern Syria buffer zone (5 Dec)
- Syria officers killed in Saudi 'accident'; reports blame Houthis (4 Dec)
- Saudi defences intercept missile aimed at Riyadh (4 Dec)
- Winter rains flood Gaza displacement camps (4 Dec)

### R5 Europe (3 more)
- Estonia warns it would close Baltic Sea if Russia attacks (4 Dec)
- Eurozone producer prices jump 13.1% in October (4 Dec)
- Lagarde chosen to head WEF after ECB term (4 Dec)

### R6 Africa (3)
- UAE quits Sudan mediation Quad (4 Dec)
- Boat sinks off Tunisia; at least 23 African migrants die (4 Dec)
- Madagascar court issues warrant for ex-president (4 Dec)

### R7 North America (4 more)
- Trump defends Nvidia chief Huang after Congress grilling (5 Dec)
- Nvidia shares tumble; US markets slide on AI fears (5 Dec)
- US jobs fall 6,000 in November ahead of Fed decision (5 Dec)
- Ex-Trump aide John Bolton jailed six months (5 Dec)

### R8 South America (3)
- Plane drops leaflets, mashed potatoes over Havana (4 Dec)
- Venezuela's Gonzalez returns from exile in Caracas (4 Dec)
- Brazil warns Mercosur allies over solo trade deals (4 Dec)

### R9 Oceania (2)
- PNG parliament rejects Bougainville independence 81-25 (4 Dec)
- Australia deepens Indonesia ties at New Asia Forum (4 Dec)

### R10 Central Asia (1)
- Militants take hostages at Barrick mine in Pakistan (5 Dec)
