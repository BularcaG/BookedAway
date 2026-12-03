# Booked Away — ad account change log

Running record of what changed, when, and why. Claude maintains this; George
makes the changes in Ads Manager.

Account `1149260060062188` · timezone America/Chicago.
Meta's "today" is the Chicago day, which runs behind UTC.

## Standing rules we work to (WeScale protocol, ads ROAS only)

Account gate on the past 7 days, checked before any ad set:

| 7-day account ROAS | Action |
| --- | --- |
| below 1.8 | stop scaling, fix creative |
| 1.8 - 2.0 | scale cautiously |
| 2.2+ | healthy, proceed |

Then per ad set, every 2-3 days, never Mon/Tue:

| 7-day ROAS | Budget |
| --- | --- |
| 2.5+ | +20% |
| 2.2 - 2.4 | +15% |
| 2.0 - 2.2 | hold |
| 1.8 - 2.0 | hold |
| 1.6 - 1.8 | -15% |
| below 1.6 | -20% |

Before applying a cut, check ad-level spend share: an ad set's number is often
dragged down by an ad that is already paused.

## Nov 17 (later) - George's changes, no Claude edits to the account

- **Back Catalog OFF.** Just Released stays on with a raised budget. Reframed
  deliberately as a discovery budget: George accepts a loss here, the job is to
  surface products with `$5`+ spend and sub-`$0.75` CPC to promote into their own
  ads. Claude had recommended cutting all of Discovery on ROAS - wrong lens for
  a discovery budget. Open: set a monthly ceiling, and a harvest cadence.
  Just Released holds 49 products, so the product_id breakdown should be close
  to complete there, unlike the 465-product main catalog.
- **Grid 3 raised `$15` -> `$25`** (not `$18`).
- **Grid 2**: G2.4 and G2.5 off (poor clicks over 4 days), G2.1 left running.
  G2.3 still off; George considering turning it back on.
- **Reader life**: Mystery Loves Company off, one other off. Left running:
  Consume more books (sold recently) and I'm With the Banned.

### Claude's read on those, for when we revisit

- **G2.3: leave off.** Lifetime `$418.55`, 1,460 clicks, **16 purchases**,
  `$26.16` CPA, **1.63 ROAS** - the only Grid 2 ad with a real sample, and it is
  below breakeven. Its 5.12 over 7 days is 2 sales on `$24.78` in its final two
  days. G2.1 is 1.83 lifetime on 3 purchases, not the 3+ the ad set shows (that
  figure is G2.3's residual spend; live ads only Grid 2 is 1.73).
- **I'm With the Banned**: CPC `$0.58` vs account `$0.45`, CTR 2.73% vs 2.14%.
  Mid on both, not "low CPC / high CTR". Letting it reach `$50`-`$75` before
  judging is still right.

## Nov 17

- **S5 Charming Village reversed**: Navy back ON, Sand OFF. Monitoring restarts
  today. Whole-run numbers that justify it:

  | Ad | Spend | Clicks | Purch | CPA | ROAS |
  | --- | --- | --- | --- | --- | --- |
  | Navy | `$186.74` | 417 | 8 | `$23.34` | **2.23** |
  | Sand | `$106.93` | 199 | 3 | `$35.64` | 1.26 |

  Navy was paused on Nov 11 off a bad 7-day window (0.80) while Sand showed
  3.44 on one purchase and `$10.14` of spend. Claude endorsed that call and
  under-weighted the small sample. Navy was the better ad throughout.
  The 4.75 Navy currently shows over 7 days is residual spend from before the
  pause, not a signal.
  **Decision point: ~Dec 1**, when Navy should reach 10 purchases at `$15`/day.

- Since Nov 13, George also: raised S3 - Copy `$100` -> `$150` (held at 2.15,
  `$18.90` CPA over 46 purchases), paused S3 - Copy Collection page, paused
  VARIANT URL All Products Catalog, added the `Design Only` and `Reader life`
  ad sets.

- 7-day account read: `$2,184.88` spend, 90 purchases, ROAS **1.76** headline /
  **1.84** live ads only / **2.02** excluding Discovery.
  Discovery is the bleed: Just Released `$113.19` for 1 sale (0.31), Back
  Catalog `$70.88` for 0.

- Grid 2 experiment result: G2.1 delivered (2.01 on `$46.78`), G2.5 did not
  (`$10.58`, zero purchases). The ad set's 3.13 headline is G2.3's residual
  spend; live ads only it is 1.73.

### Standing rule added

Do not judge an individual **ad** on fewer than ~10 purchases (roughly
`$250`-`$350` of spend at current CPAs). At `$15`/day one ad produces 4-5
purchases a week, so a 7-day window is 4-5 data points and one sale shifting
days swings ROAS by half. Ad **set** level reaches 10 purchases far sooner and
has been the more reliable read.

## Nov 12

- Grid 3 budget `$40` -> `$15`. The `$40` day spent `$54.21` for 0 purchases
  and 2 add-to-carts. Note the `$15` level has not been tested since.
- Back Catalog (Discovery) running again, `$8.93`, 0 purchases.
- S5 Charming Village on watch: `$14.20`, 0 purchases, **0 add-to-carts**.
  George cuts it tomorrow if it produces nothing.

## Nov 11

- Grid 3 budget `$12.50` -> `$40` (acting on its 2.46 7-day ROAS).
- Grid 2 ad set reactivated at `$12.50` with G2.3 paused, leaving G2.1, G2.2,
  G2.4 and G2.5 to compete. Claude paused G2.3 (`120255741036190110`); George
  stopped the rest of that sequence.
- Paused: Frame Catalogs campaign, COST CAP Campaign 08/30.
- Paused ads: Charming Village White_Navy (S5), 3.2 (S3 - Copy Collection page).
- Draft built, not published: **Scaling - Winners** campaign
  `120256023439890110`, CBO `$25`/day, highest volume, one ad set `Winners`
  `120256023442620110` holding three ads on reused creative IDs:
  - W1 `120256023443760110` - Catalog Ad 3, creative `2469983006830434`
  - W2 `120256023446040110` - VARIANT URL Catalog Ad, creative `1258985669356260`
  - W3 `120256023447780110` - 3.2 single image, creative `1704328048030581`
  Outstanding: W1 and W2 still carry Advantage+ enhancements that have to be
  switched off by hand in Ads Manager; the MCP refuses that for catalog ads.

## Earlier

- S4 and S6 (Little Grey Cells) ad sets paused.
- Nine `OLD-REMOVE` draft ads from the S4/S5 rebuild still sit in the Ads
  Manager draft and have to be deleted by hand before that draft publishes.

## Known data quirks

- Meta under-reports purchases. Nov 11: Meta 16, Shopify 19 (-16%).
- `product_id` breakdowns are variant level and cap at 1,000 rows per request,
  so product analysis is always a partial sample.
- An ad set's 7-day ROAS keeps the spend of ads paused during that window for
  up to a week afterwards.

## Budget tiers (agreed Nov 17)

Replaces percentage laddering at small budgets, where +20% of `$15` is `$3` and
decides nothing.

| Tier | Budget | Rule |
| --- | --- | --- |
| Test | `$15`/day, fixed | No laddering. Hold until 10+ purchases, then promote or kill. |
| Promote | one jump to `$50` | On 10+ purchases at 2.5+. Expect a 3-5 day dip; do not judge inside it. |
| Scale | `$50`+ | +25% every 3 days. Percentages start working once the base is real. |

Gate on **purchase count first, ROAS second**. At `$15`/day a 7-day ROAS is 4-5
data points, which is what misled on Sand, G2.5 and Navy.

George's open concern, which is partly right: a big jump destabilises an ad set
more at a small base than a large one, so `$50` -> `$100` feels safer than
`$12.50` -> `$50`. See the marginal-returns note below.

Why it matters structurally: at a `$22` CPA an ad set needs roughly `$155`/day to
reach the 50 conversions a week that exit learning. `$15`/day gives ~5. Ten ad
sets at `$15` are ten things that cannot learn. S3 - Copy at `$150`/day does 46
purchases a week and holds 2.15 - the only ad set with enough budget to
optimise, and the best performer.

## Sleeper test shortlist (Nov 17)

Ten designs to test as two ad sets of five. Selection rule: real Shopify sales
with almost no ad spend behind them (latent demand), or tiny spend that bought
abnormally cheap clicks (working hook, never funded).

Data: Meta `product_id` breakdown Aug 19 - Nov 17 (four pulls, 1,000-row cap)
joined to Shopify product sales 90d and variant sales 180d. No Clarity tool was
available in the session, so there is no heatmap input in this.

### Ad Set A - latent demand (never advertised)

| Design | Shopify 90d | Ad spend 90d | Colours |
| --- | --- | --- | --- |
| Rolling Ladder Bookshelf | 30 ord / `$979` | `$0.00` | Sand, Light Blue |
| I'm Sure It's Nothing | 20 ord / `$575` | `$0.13` | Black, Dark Chocolate |
| Book Club Gang | 8 ord / `$376` | `$0.00` | Sport Grey, Light Blue |
| Peaceful Village Murder | 10 ord / `$307` | `$0.00` | Sand, Light Blue |
| I've Been Framed | 8 ord / `$243` | `$0.86` | Black, Navy |

Book Club Gang carries the highest AOV in the store at `$46.23` - it sells in
pairs.

### Ad Set B - proven hook (micro-tested)

| Design | Shopify 90d | Spend | CPC | CTR | Colours |
| --- | --- | --- | --- | --- | --- |
| Steeped in Mystery | 13 ord / `$379` | `$5.84` | `$0.34` | 2.77% | Navy |
| Tea, Knitting and Mayhem | 10 ord / `$300` | `$26.44` | `$0.27` | 4.39% | Heather Indigo |
| Cozy Mystery Defined | 8 ord / `$224` | `$3.07` | `$0.19` | 6.72% | Black, Navy |
| Bookish Eye Chart | 8 ord / `$211` | `$2.92` | `$0.22` | 4.18% | Navy, Dark Heather |
| Small Village Warning | 6 ord / `$182` | `$5.36` | `$0.14` | 6.12% | Navy, Dark Heather |

Account baseline at the time: CPC `$0.45`, CTR 2.14%. Small Village Warning
bought clicks 3x cheaper; Cozy Mystery Defined nearly doubled the best-ever
account CTR. Both on under `$6`, so small samples.

### Colour rule found in the variant data

Colour comes from Shopify variant sales, never Meta clicks (Charcoal led every
Meta click metric on Charming Village and had sold one shirt in 90 days).

| Design character | Winning ground | Evidence |
| --- | --- | --- |
| Illustrative / cozy scene | Sand + Light Blue | Rolling Ladder: Sand 14, LB 10 of 33 |
| Text-heavy one-liner | Black + Dark Chocolate | I'm Sure It's Nothing: Black 10, DC 9 of 24 |
| Bold graphic statement | Navy | Steeped in Mystery: Navy 8 of 14 |
| Vintage / heathered | Heather Indigo | Tea Knitting: HI 6 of 10 |

Two have genuinely flat colour data and their colours are assigned by the rule
above, not their own sales - treat as unproven:

- Cozy Mystery Defined: Navy 2 / Black 2 / Military Green 2
- Bookish Eye Chart: Dark Heather 2 / Military Green 2 / Navy 2 / Black 2

Military Green appears twice in each and has never been pushed anywhere. If
either shows life, Military Green is the next variant to add.

### Build notes

- XL, L and 2XL carry nearly all of these. Catalog ads pick a variant image,
  not a size, so check L/XL/2XL are in stock.
- CBO will not split evenly across five products. Meta concentrates on whoever
  bites first, which suits a sleeper hunt, but a dud can absorb the ad set.
  Check the `product_id` breakdown at day 5-7 and prune.
- `$15`/day across five is ~`$3`/day each. At a `$12` CPA the **ad set** reaches
  the 10-purchase threshold in ~10 days; an individual **product** would take
  over a month. So judge the ad set on purchases, and judge products on the
  day 5-7 breakdown prune.

### Not a sleeper - do not put in these ad sets

**Cabot Cove Population Declining**: 33 orders, `$994` in 90 days on `$63.59`
spend, `$0.23` CPC, 3.67% CTR across 278 clicks. Navy 21 of 33, Black 11. That
is a funded-but-starved winner with a real sample. Belongs in Scaling - Winners
with Grid and Murder Capital, not in a `$15`/day test beside four unknowns.

### Caveat to carry forward

The revenue-per-ad-dollar ratios on these products are **not ROAS**. Anything
with `$0`-`$6` of spend earned nearly all its revenue through email, the
collection page and organic browsing. The thesis is "demand exists without paid
push," not "this converts at 70x." Expect first paid numbers well below the
ratio.

## Scaling campaign: abandoned, and why (Nov 18)

The `Scaling - Winners` draft (`120256023439890110`) no longer exists. The draft
list is empty and the campaign ID returns "not campaign entities in the
requested ad account." Nothing to resume.

**Decision: do not rebuild it.** The reasoning matters more than the decision.

By the 10-purchase rule, exactly one ad in the account is proven:

| Ad | Ad set | 30d purch | 7d purch | 7d ROAS | 7d CPA |
| --- | --- | --- | --- | --- | --- |
| 3.2 | S3 - Copy | 79 | 45 | 2.10 | `$18.81` |

Next best over 30d: Charming Navy 8, 3.1 7, G3.6 6, G3.9 4. All under the bar.

A CBO of "winners" fails both ways:

- **With 3.2 in it**: CBO funds whoever converts first, so 3.2 takes the budget.
  That re-runs the main ad in a second campaign, bidding into its own audience
  and splitting its learning signal. S3 - Copy is the **only ad set at learning
  SUCCESS** in the account. Do not fork it.
- **Without 3.2**: nothing proven is in it. A test ad set with a scaling label.

The real diagnosis: the account is stuck near `$300`/day because it has **one
engine**. A scaling campaign re-spends on the first engine instead of building a
second one.

## Ad set table, 7d (Nov 18)

| Ad set | Budget/day | Spend | Purch | ROAS | CPA | CTR | Learning |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Grid 2 - Murder Capital | `$12.50` | `$102.40` | 7 | **3.13** | **`$14.63`** | 3.65% | FAIL, 12 conv |
| S3 - Copy | `$150` | `$869.27` | 46 | 2.15 | `$18.90` | 2.14% | **SUCCESS** |
| S3 | `$20` | `$140.67` | 7 | 1.83 | `$20.10` | 1.97% | FAIL, 47 conv |
| Grid 3 | `$25` | `$145.51` | 4 | 1.76 | `$36.38` | 3.23% | LEARNING, 4 conv |
| Design Only | `$15` | `$74.56` | 2 | 1.67 | `$37.28` | 2.28% | LEARNING |
| S5 - Charming Village | `$15` | `$103.63` | 3 | 1.61 | `$34.54` | 2.17% | FAIL, 11 conv |
| S3 - Copy Collection page | `$25` | `$159.90` | 5 | 1.11 | `$31.98` | 1.72% | PAUSED |
| Reader life | `$15` | `$99.63` | 3 | 1.09 | `$33.21` | 2.12% | LEARNING |

Account 7d: `$2,183.44` spend -> `$3,838.16` revenue = **1.76 blended ads ROAS**.

## Advice given Nov 18 (George executes)

1. **Grid 2 - Murder Capital `$12.50` -> `$25`.** Best ROAS *and* best CPA in the
   account, on the smallest funded budget. Matches the tier rule (15 and under
   bumps first to 25). This **is** the scaling move; it already exists.
2. **Discovery off or capped to `$10`.** `$184.07` -> `$34.86` over 7d, 0.19
   ROAS, roughly `$26`/day of loss. Funds everything else here.
3. **Grid 3: prune, do not fund.** Grid 3 spent `$145.51` for 4 purchases /
   `$256.53`. G3.6 alone spent `$96.11` for **4 purchases / `$256.53`** -
   identical. The other `$49` produced zero. G3.6 alone is 2.67 ROAS; siblings
   drag the set to 1.76. Pause G3.8/G3.7/G3.10 so G3.6 gets the full `$25`. Do
   not raise the budget until the set's number reflects G3.6.
   Same spend-share trap as ad 3.2 in the Collection page set. Recurring in the
   grid ad sets.
4. **Cabot Cove: build it as a one-product catalog ad set, `$15`/day.** Catalog
   `2180057345773467` (same one the live Cozy Mystery set `26107768175558888`
   uses), product set filtered to Cabot Cove Population Declining only. Its 33
   orders came from catalog delivery, so this concentrates budget on the asset
   that already works - no new creative gamble, no missing post ID. The
   single-image version comes later as a creative test beside it.
   Caveat: a one-product catalog ad loses Meta's product-to-person matching and
   can come in under the broad catalog. It is a test.

Budget math: Discovery off frees ~`$26`/day; Grid 2 takes `$12.50`, Cabot Cove
`$15`. Net -`$1.50`/day, so no increase in total spend.

Deferred: the `$24`/`$28`/`$32` bid cap ABO ladder. The three live bid cap
campaigns spent `$26.66` combined over 7d for **zero purchases** - still priced
out. Worth doing, but after items 1-3.

## Correction to the Nov 17 sleeper note

I wrote "Navy is 21 of its 33 sales, Black is 11" for Cabot Cove Population
Declining as though Navy had won a colour contest. It had not: **the product
only exists in Black and Navy.** 12 catalog variants = 2 colours x 6 sizes, all
in stock and `eligible`.

Navy beating Black 2:1 is still real, but the missed point is the opportunity: a
design with 33 orders and a `$0.23` CPC is offered in only two colourways.
Adding **Dark Chocolate** and **Sand** - the grounds carrying the other proven
designs - is likely worth more than any ad-level change.

Feed checked for a price mismatch (a common silent killer): clean. `$39.99` list
/ `$29.99` sale, matching the store, so Meta shows a visible discount.

## Already built by George (Nov 18)

`Sleeper 1` and `Sleeper 2` ad sets are live at `$15`/day each, `$0` spent.
Leave them to spend; first read at day 5-7 on the `product_id` breakdown.

## Bid cap headroom pattern (Nov 19)

Every bid cap ad set ever run, by lifetime numbers:

| Cap | Campaign | Spend | Purch | CPA | ROAS |
| --- | --- | --- | --- | --- | --- |
| `$26` | 08/10 | `$4,375.89` | **222** | `$19.71` | **2.36** |
| `$29` | 08/13 | `$3,851.24` | **172** | `$22.39` | 2.07 |
| `$26` + Shop | 09/19 | `$758.72` | 31 | `$24.47` | 1.92 |
| `$23` | 08/09 | `$400.77` | **20** | `$20.04` | **2.00** |
| `$25` | 08/10 | `$118.67` | 9 | `$13.19` | 2.58 |
| `$28` | 08/13 | `$236.50` | 8 | `$29.56` | 1.70 |
| `$27`/`$24`/`$26`/`$22`/`$21`/`$20` | various | <`$75` ea | 0-3 | - | noise |

Four caps clear the 10-purchase bar: `$26`, `$29`, `$26`+Shop, `$23`. Three
cleared 2.0 ROAS.

### The finding: headroom predicts ROAS, monotonically

Sorted by the gap between the cap and the CPA actually achieved:

| Cap | CPA achieved | Headroom | ROAS |
| --- | --- | --- | --- |
| `$25` | `$13.19` | **47%** | 2.58 |
| `$26` | `$19.71` | 24% | **2.36** |
| `$29` | `$22.39` | 23% | 2.07 |
| `$23` | `$20.04` | 13% | 2.00 |
| `$26` + Shop | `$24.47` | 6% | 1.92 |
| `$28` | `$29.56` | **-6%** | 1.70 |

No exceptions. When the cap sits tight against what Meta can buy, delivery
scrapes the bottom of what is available at that price and ROAS falls with it.

Note `$28` achieved a CPA **above its own cap** (`$29.56`). A bid cap limits the
bid, not the realised CPA.

### Supersedes the `$24`/`$28`/`$32` ABO ladder

That earlier recommendation predates this audit and should not be used:

- A 3-rung ladder at `$20`/day each reproduces the fragmentation that left 13 of
  14 bid cap ad sets never exiting learning. The one that worked ran
  `$64`-`$73`/day.
- `$32` would never bind against a current achievable CPA of `$15`-`$20`. A cap
  that far above CPA is Highest Volume with extra steps.

### Current recommendation

**One ad set, cap `$26`, `$50`-`$75`/day.** `$26` has 222 purchases behind it and is
the only bid cap ad set that ever exited learning. Current CPAs (Grid 2
`$14.63`, +SHOP `$16.75`, 3.2 `$18.32`) are better than August's, so `$26` gives
more headroom now than it did then.

`$24` is the defensible tighter alternative. **Do not go above `$28`** - it is the
only funded cap that overshot its own ceiling, and `$29`'s 2.07 came with a
`$22.39` CPA.

Sequencing: run this after All Stars has had its 14-day read, not alongside it.

## Consolidated plan (Nov 19)

Detail lives in `scaling-campaign-architecture.md` and the Nov 18/19 entries
above. This is the running order.

### Now

1. **Launch All Stars.** One ad set, 4 ads, CBO `$75`/day, Highest Volume,
   7d click / 1d view, product set `26107768175558888` on the ad set.
   Post IDs verified Nov 19 against the API:
   - `518476831357470_122200884098746577` - 3.2, voice hook
   - `518476831357470_122196922484746577` - 3.3, discount hook
   - `518476831357470_122181500744746577` - +SHOP catalog
   - `518476831357470_122200221446746577` - G3.6, Book Lovers grid
2. **Fund it:** Discovery off (0.19 ROAS, ~`$26`/day), `S3 - Copy` `$150` -> `$100`.
3. **Pause the originals once All Stars spends:** 3.2 in `S3 - Copy`, 3.3 in
   `S3`, +SHOP in `Cozy Mystery Catalog`. Objects stay, just paused.
4. **Grid 2 - Murder Capital `$12.50` -> `$25`.** Best ROAS (3.13) and CPA
   (`$14.63`) in the account on its smallest budget.

### Then: 14 days, no changes

At `$75`/day that is ~55 purchases. Before that the number is noise.

### After the read: the bid cap

One ad set, **`$26` cap, `$50`/day, +SHOP creative only**
(`518476831357470_122181500744746577`). Not the old catalog post
(`518476831357470_122190359684746577`, dead since Oct, `$0.81` in 7 days - a cap
on a dead creative stalls on day one). Not two ad sets. Not a ladder.

Waiting is deliberate: the cap should be set from the CPA All Stars actually
achieves, not August's. `$17` CPA -> `$26` cap; `$22` CPA -> `$28`-`$30`.

### Parked, in order

- Grid 3 prune (G3.8, G3.7, G3.10, G3.1, G3.3 spend with zero purchases)
- Cabot Cove one-product catalog ad set, `$15`/day
- Archive old bid cap / cost cap campaigns (`$26.66`/7d for zero purchases,
  13 of 14 ad sets never learned, `$125`/day combined if they wake)

### Standing risk

Three of the four All Stars carry "Save 25% For A Limited Time!" - the line that
took out five catalog ads at once in October. 3.2 is the only hedge and is also
the highest-volume performer.

**Highest-value creative work for the next two weeks: a second ad with no
discount in the copy**, to separate whether 3.2 wins on the joke or on the
absence of the offer.

## Account review (Nov 19, 7d windows)

Account: `$2,192` -> `$3,936`, **1.80 blended** (up from 1.76 on Nov 18).
**Three ad sets at learning SUCCESS**, up from two.

### What moved since Nov 18

| Ad set | Budget | Nov 18 | Nov 19 | |
| --- | --- | --- | --- | --- |
| **S3** | `$20` | 7 purch, 1.83 | **10 purch, 2.48** | now SUCCESS |
| **+SHOP** (Cozy Mystery) | `$20` | 8 purch, 2.19 | **9 purch, 2.56** | SUCCESS |
| S3 - Copy | `$150` | 46 purch, 2.15 | 49 purch, 2.09 | flat |
| Grid 2 | `$12.50` | 7 purch, **3.13** | 5 purch, 2.17 | down |
| Grid 3 | `$25` | 4 purch, 1.76 | 4 purch, 1.66 | down |
| Reader life | `$15` | 3 purch, 1.09 | 3 purch, 1.00 | down |
| Discovery "Just Released" | `$15` | - | 1 purch, **0.28** | bleeding |

### The starvation problem

| Ad set | ROAS | CPA | Purch | Learning | Budget |
| --- | --- | --- | --- | --- | --- |
| +SHOP | **2.56** | **`$14.55`** | 9 | SUCCESS | ~`$20` |
| S3 | **2.48** | **`$14.28`** | 10 | SUCCESS | `$20` |
| S3 - Copy | 2.09 | `$18.58` | 49 | SUCCESS | `$150` |

`$150`/day on the weakest SUCCESS unit, `$40`/day on the two best. S3 crossed 10
purchases at 2.48 - it passes the graduation bar outright.

### Advised Nov 19 (George executes)

**Off:**
1. Discovery -> "Just Released": `$123.49` for 1 purchase, 0.28 ROAS, `$123` CPA.
   ~`$17.60`/day. Biggest single leak. (Back Catalog and Proven already paused.)
2. Reader life: `$108.58`, 3 purchases, 1.00 ROAS. Every ad inside 1.17-1.21.
   ~`$15.50`/day.

**Scale:**
1. S3 `$20` -> `$50`
2. Cozy Mystery Catalog `$20` -> `$40`
3. Grid 2 `$12.50` -> `$25` (advised Nov 18, still not done)

Funded by the two cuts (`$33`/day) plus S3 - Copy `$150` -> `$120`.

### Two misleading numbers

- **S5 - Charming Village reads 2.10** but all of it is from
  `Charming village black_Sand`, which is **paused**. The live ad, Navy, has
  spent `$10.79` with **zero purchases**. The Navy call has not validated. Same
  paused-ad-in-window quirk logged Nov 17.
- **Grid 3 reads 1.66** but G3.6 alone is **2.39 on `$107.48`** with all 4
  purchases. The drag is G3.4 and G3.2 spend lingering after pausing. Grid 3 is
  now essentially G3.6 and is fine.

### Structural: new ad sets cannot get delivery

Five for five, all created in the last three days:

| New ad set | Budget available 7d | Spent |
| --- | --- | --- |
| Sleeper 1 | ~`$105` | `$5.91` |
| Sleeper 2 | ~`$105` | `$6.06` |
| Scaling Campaign | ~`$75` | `$0.43` |
| Ad Set 17 | ~`$25` | `$0` |
| Ad Set 18 | ~`$25` | `$0` |

Established ads win the auctions; new creative cannot get enough delivery to
prove itself. **The sleeper test has effectively not run** - `Book Club Gang`
and `cozy mystery_Black` have zero impressions, `Small Village Warning` has
three.

Likely the same auction-dedupe mechanism as the Scaling Campaign clones
(1,270:1 against them). Not certain, but five-for-five is a pattern. Taking
`$33`/day of established delivery off the board should give new ad sets room.

Solve this before launching anything else new, or the next test repeats it.

`Ad Set 17` and `Ad Set 18` (`$12.50`/day each, `$0` spent) are George's; contents
unknown here.

## Nov 19 day review

**Profitable day, confirmed against Shopify.**

| | Meta | Shopify | Gap |
| --- | --- | --- | --- |
| Purchases | 15 | **20** | **-25%** |
| Revenue | `$808.33` | **`$1,000.63`** | -19% |
| ROAS on `$450.29` spend | 1.80 | **2.22** | -0.42 |

Wider under-report than the -16% logged Nov 11. **Every Meta ad-set ROAS is
understated by roughly 20%**, so break-even in Meta's numbers sits near 1.45,
not 1.8. Use that when judging ad sets.

**Spend `$450.29`, up ~44% from the ~`$313`/day prior average.**

### Standouts

**`Almost Idyllic_Sand`** (Ad Set 17) - the find of the day:
`$10.47` -> 2 purchases, `$126.83`, **12.11 ROAS, `$5.24` CPA**, CTR 3.70%.
Produced all of Ad Set 17's results on 60% of its budget. `$63.42` per order -
multi-item baskets. Two purchases is noise; watchlist, do not scale yet.

**S3 at `$40` - the raise worked with no dip:** `$50.73` -> 4 purchases,
**3.91 ROAS, `$12.68` CPA**, CTR 2.95%. The Nov 18 zero day was noise, exactly
as its CPC (`$0.27`, best of 8 days) and CTR (2.90%, highest) indicated.

**S5 - Charming Village:** `$19.05` -> 1 purchase at **`$119.96`**. 6.30 ROAS.
**Grid 3:** `$26.84` -> 2 purchases, 2.37, `$13.42` CPA, CTR 3.88%. Recovered
after the prune.

### Problems

1. **S3 - Copy worst day:** `$156.78` -> 5 purchases, **1.69 ROAS, `$31.36`
   CPA**, CTR down to **1.71%** from 2.1-2.3%, CPC up to `$0.58`. 35% of daily
   spend. CTR falling *and* CPC rising together is the decay signature, not the
   noise signature. Watch closely.
2. **Discovery "Just Released" still running:** `$17.85`, 0 purchases,
   **CPC `$1.98`** - 4-6x everything else. Flagged four times now.
3. **Grid 2 still at `$12.50`** with the **highest CTR in the account (4.07%)**.
   Flagged four times.

### The sleeper test is still not testing the sleepers

Delivery resolved once the Scaling Campaign was paused, but inside each ad set
one ad takes everything:

| Ad set | Ad taking the budget | Spend | Share |
| --- | --- | --- | --- |
| Sleeper 1 | `cozy mystery_Black` (now paused) | `$17.21` | **100%** |
| Sleeper 2 | `I read past my bedtime dark_Black` | `$17.64` | 97% |
| Ad Set 18 | `Bookmarks Are for Quitters_Black` | `$15.21` | 88% |

The shortlisted designs - **Rolling Ladder Bookshelf, Book Club Gang, Steeped in
Mystery, Small Village Warning, Tea Knitting, Peaceful Village Murder, I've Been
Framed** - all sit at **`$0` spent, 0-1 impressions**.

~`$35`/day is buying a test of two ads that were never on the shortlist, neither
of which converted. To read the actual sleepers they need ad sets where they
cannot be crowded out: far fewer ads per ad set, or one each.

### AOV recovery

**`$46.14`** on Nov 19, against `$39.40` during the squeeze and `$44.61` before
it. If it holds, CPA tolerance rises meaningfully above the `$18`-`$22` the
plans assume.

### Also live

- `Scaling Campaign` is CAMPAIGN_PAUSED - closed as advised.
- `Ad Set 19 Cabot Cove` built: `$9.26` over 3 ads, 0 purchases, too early.
- `Bid Cap 11/19` `$26`: `$3.97`, **CPC `$0.33`**, CTR 3.21%, 374 impressions,
  0 purchases. Spending but far under budget. Day 2 - check again ~Nov 22; if
  still under ~`$15`/day, raise the cap to `$28`-`$30`, do not kill it.

## Account review (Nov 21): multi-window

| Window | Meta spend | Meta ROAS | Shopify orders | Shopify rev | **Real ROAS** |
| --- | --- | --- | --- | --- | --- |
| 7d (14-20) | `$2,595` | 1.68 | 125 | `$5,425` | **2.09** |
| 3d (18-20) | `$1,257` | 1.86 | 65 | `$2,970` | **2.36** |
| Today (partial) | `$114` | 3.73 | 9 | `$535` | **4.71** |

**Trending up.** Daily revenue ~`$614`/day (Nov 14-17) -> ~`$990`/day
(Nov 18-20), **+61%**. Orders 12-18/day -> 20-24/day.

Tracking gap steady at **-18% orders, -20% revenue**. Break-even in Meta's
numbers ~1.45.

### Cut list - `$78`/day producing nothing

| Ad set | 7d spend | 7d purch | 7d ROAS | Last 3d |
| --- | --- | --- | --- | --- |
| Just Released (Discovery) | `$118.11` | **0** | - | `$50.93`, 0, CPC `$1.24` |
| Reader life | `$113.43` | 2 | 0.61 | `$44.27`, 1, 0.79 |
| Retargeting | `$103.46` | 2 | 1.00 | `$43.36`, 1, 0.80 |
| Design Only | `$101.03` | 3 | 0.92 | `$38.42`, 1, 0.91 |
| Sleeper 2 | `$58.29` | **0** | - | `$52.23`, **0** |
| Sleeper 1 | `$50.89` | **0** | - | `$44.98`, **0** |

`$545`/7d -> 7 purchases. ~1.0 even grossed up for tracking. Three have produced
**zero purchases in a week**. Sleepers: `$109` spent, zero purchases, still not
testing the shortlisted designs.

### Scale

**Grid 2 still `$12.50`** - flagged every session since Nov 18:

| | 7d | 3d |
| --- | --- | --- |
| ROAS | 2.60 | **3.42** |
| CPA | `$14.81` | **`$13.30`** |
| CTR | 3.39% | 3.66% |

**S3 at `$40` proves scaling works here:** 7d 3.09 / `$12.78`; 3d **3.36 /
`$12.40`**; today 5.64. Doubled on the 20th and got *better* - no dip at all.
Earned the next rung: **`$40` -> `$50`**.

### Correction: the S3 - Copy decay call was wrong

Called decay Nov 19 off a single 1.69 day. It recovered:

| | 7d | 3d |
| --- | --- | --- |
| ROAS | 2.03 | **2.41** |
| CPA | `$19.91` | **`$17.30`** |

Should have applied the own-rule (one day is noise) instead of reacting on the
account's biggest ad set. CTR *is* still drifting - 2.05% (7d) -> 1.90% (3d) ->
1.46% (today) - so keep watching that specifically, but leave the budget alone.

### New problem: +SHOP catalog has stopped converting

| | 7d | 3d |
| --- | --- | --- |
| Spend | `$134.44` | `$61.65` |
| Purchases | 4 | **0** |
| ROAS | 0.99 | - |

Was the best unit in the account two days ago (2.56, `$14.55` CPA). Now three
days at zero on `$62`. Same shape as the October catalog collapse. **One more
zero day = five days = done.**

### Bid cap is priced out - raise to `$28`

`Bid Cap 11/19` `$26`: **`$10.39` over 7 days** on `$50`/day (~`$1.50`/day).
CPC `$0.47`, CTR 2.53% both healthy - it just is not winning auctions. Textbook
priced-out: raise, do not kill.

Corroborating: the old **`$28 target`** did `$17.96` -> **2 purchases at `$8.98`
CPA** this week, `$9.21` -> 2 purchases in the last 3 days. `$28` is finding
what `$26` cannot.

### Also

- **AOV climbing:** `$34` (Nov 14-15) -> `$43`-`$46` (Nov 18-19) -> **`$55.63`
  today**. Nov 20 dipped to `$35.74`, so noisy, but the direction widens CPA
  tolerance.
- **Ad Set 17 / `Almost Idyllic`**: both purchases were Nov 19, nothing in the
  three days since. The 12.11 was a one-off. Leave running, do not act.

## Cadence change (Nov 21): daily / intraday for Black Friday week

George is moving to day-to-day and sometimes 2-3 changes per day through BF.
Demand started ramping ~Nov 18. Standing format from here:

**Each check pulls:** yesterday full day by ad set, today's partial, Shopify
daily for the real number, 7d for context. Meta under-reports ~20%, so always
reconcile against Shopify.

**Scale triggers (BF week):**
- 3+ purchases yesterday at 3.0+ real ROAS -> +50-100% that morning
- Spending at or near cap -> raise regardless, volume is being left behind
- Afternoon re-check: pacing at or above yesterday's ROAS -> another +25-30%

**Kill trigger (tighter than normal):** zero purchases on `$25`+ over 48h ->
pause. Opportunity cost during BF outweighs the usual patience.

**Post-BF warning:** fast scaling works now because rising demand masks the
usual post-raise dip. When demand drops the elevated budgets remain. **Diarise
~Dec 2 to walk everything back to what its ROAS then justifies.**

## Nov 19-21 daily

| | Spend | Meta purch | Shopify orders | Shopify rev | **Real ROAS** |
| --- | --- | --- | --- | --- | --- |
| Nov 19 | `$450.29` | 15 | 20 | `$1,000.63` | **2.22** |
| Nov 20 | `$378.71` | 17 | 24 | `$969.75` | **2.56** |
| Nov 21 (to ~10am) | `$117.02` | 8 | 9 | `$534.73` | **4.57** |
| 7d context | `$2,595` | 103 | 125 | `$5,425` | 2.09 |

Spent `$72` *less* on the 20th than the 19th and held revenue - efficiency
improving, not just volume.

### S3 is the scale candidate

| | Spend | Purch | ROAS | CPA |
| --- | --- | --- | --- | --- |
| Nov 19 | `$50.73` | 4 | 3.91 | `$12.68` |
| Nov 20 | `$38.71` | 5 | **4.55** | `$7.74` |
| Nov 21 | `$13.19` | 2 | 5.44 | `$6.60` |

On a `$40` budget, spending `$38`-`$50` - not even hitting its cap.
**Advised `$40` -> `$80`.**

### Grid 2 Nov 20: `$11.47` -> 3 purchases, **11.91 ROAS**, CTR 4.13%

Still `$12.50`. **Advised `$12.50` -> `$30`.**

### S3 - Copy recovered: 1.69 -> 2.12 -> **7.59**

Confirms the Nov 19 decay call was wrong. But **CTR keeps sliding: 1.70% ->
1.86% -> 1.53%**. Revenue fine, attention is not. Watch, do not cut.

### Retargeting woke up - reversing yesterday's cut advice

`$5.72` -> **2 purchases, 17.43 ROAS, CTR 3.46%** today after two days at zero.
Almost certainly the email George sent landing. **Keep it on.**

### Cut list: `$210` over three days for zero purchases

| Ad set | 3d spend | Purchases |
| --- | --- | --- |
| +SHOP catalog | `$45.95` | **0** |
| Just Released | `$38.10` | **0** |
| Sleeper 2 | `$37.67` | **0** |
| Sleeper 1 | `$32.05` | **0** |
| Cabot Cove | `$28.81` | **0** |
| Design Only | `$27.40` | **0** |

~`$70`/day during the best demand window of the year. **+SHOP is confirmed dead**
- fifth zero day after being the account's best unit on Nov 19.

### Data quirk worth remembering

`filtering` on `amount_spent` combined with `time_increment` corrupts the daily
rows - big ad sets came back as `$0` on days they spent hundreds. **Use
`object_ids` instead of `filtering` whenever pulling a daily breakdown.** Same
class of bug as `sort` being silently ignored (logged Nov 18).

## Nov 21 (afternoon): George's changes + funnel analysis

### Changes George made

- **Cut:** Sleeper 1, Sleeper 2, Design Only, Ad Set 19 Cabot Cove (~`$60`/day)
- **S3 `$40` -> `$80`**
- **Kept +SHOP** - his main catalog, discovery function, 17 add-to-carts
- **Kept Just Released** - watching whether new designs get attention, small budget
- **Kept Retargeting** - low-hanging fruit, may build a second one
- **Grid 2 held at `$12.50`** - correctly noting the 11.91 came from a single day
  with 3 purchases. Applying the one-day rule; right call.

Net budget: -`$60` cut, +`$40` to S3 = **~`$20`/day headroom unused.**

### Funnel by ad set, Nov 19-21 - the key table

| Ad set | Spend | ATC | Checkout | Purch | ATC->Purch | Cost/ATC |
| --- | --- | --- | --- | --- | --- | --- |
| S3 | `$103.74` | 25 | 17 | 11 | **44%** | `$4.15` |
| S3 - Copy | `$340.54` | 43 | 24 | 17 | **40%** | `$7.92` |
| Retargeting | `$36.89` | 4 | 3 | 2 | 50% | `$9.22` |
| Ad Set 17 | `$31.50` | 7 | 4 | 2 | 29% | `$4.50` |
| `$28 target` | `$11.31` | 7 | 3 | 2 | 29% | **`$1.62`** |
| S5 | `$39.73` | 7 | 2 | 1 | 14% | `$5.68` |
| **+SHOP** | `$46.14` | **17** | **6** | **0** | **0%** | **`$2.71`** |
| Grid 3 | `$59.61` | 2 | 1 | 2 | - | **`$29.81`** |
| Just Released | `$38.84` | **1** | 0 | 0 | - | **`$38.84`** |

### CORRECTION: +SHOP is not dead - its checkout is broken

Second-cheapest add-to-carts in the account (`$2.71`) and **zero** conversions.
**17 ATC -> 6 initiated checkouts -> 0 purchases.** Every other ad set converts
50-71% of initiated checkouts; this one converts **0 of 6**.

Not a creative or audience problem. Something breaks at checkout. Leading
suspect: it is the only ad set using the **Facebook Shop destination**.

**Action: George to tap his own +SHOP ad, add to cart, attempt purchase.** If it
breaks he has been paying `$15`-`$20`/day for traffic that cannot convert, right
before BF.

I was wrong to group this with the dead ad sets on Nov 20-21. George's instinct
to keep it was correct.

### But Just Released is a different case

`$38.84` -> **1 ATC**, 0 checkouts, 0 purchases. `$38.84` per add-to-cart.
+SHOP finds interest; Just Released finds nothing. Three days as a discovery
catalog produced one cart click. **Give it until Monday, then cut.**

### Grid 3 is now the weakest funded ad set

CTR 3.30% (healthy) but **`$29.81` per ATC** and **1.07 ROAS** on `$25`/day -
double Grid 2's budget. People click and do not want the product. This is the
budget Grid 2 could use.

### `$28` bid cap keeps showing up

`$1.62` per ATC - cheapest in the account - converting at 29% on `$11.31`.
Second independent signal for `$28`. Strengthens the case for taking
`Bid Cap 11/19` from `$26` -> `$28`.

### Bid cap raised (Nov 21)

`Bid Cap 11/19` ad set `$26` -> **`$28`**. Edited in place rather than rebuilt -
0 conversions and `$13.60` lifetime spend meant no learning state to protect.

Prior state: ~`$4.50`/day on a `$50`/day budget, 0 ATC, 0 purchases, CPC
`$0.52`, CTR 2.54%.

**Read it at 48h (Nov 23):**
- Spend climbs above ~`$15`/day -> it was priced out, let it run
- Still under ~`$15`/day -> the cap is not the problem, the **creative** is.
  Swap the ad to the +SHOP post `518476831357470_122181500744746577` to inherit
  90 purchases of social proof instead of a fresh post with none.

Supporting the second path: the old `$28 target` runs the *established* catalog
creative and gets ATCs at `$1.62` converting at 29% - same cap, proven creative,
works fine. The new ad set's problem is most likely zero social proof.

## Open watch list (as of Nov 21 evening)

1. **+SHOP checkout test** - George to buy from his own ad. 17 ATC / 6 checkouts
   / 0 purchases. Highest priority.
2. **S3 at `$80`** - raised from `$40` today after 3 days at 3.9+. Did it hold?
3. **Grid 2 at `$12.50`** - held deliberately; a second producing day is the
   trigger to raise.
4. **Bid cap `$28`** - read Nov 23 per above.
5. **Just Released** - cut Monday unless ATCs start (1 ATC in 3 days).
6. **Grid 3** - weakest funded ad set: `$29.81`/ATC, 1.07 ROAS, on `$25`/day.
7. **~`$20`/day headroom** still unallocated after the cuts.
8. **S3 - Copy CTR sliding** - 1.70% -> 1.86% -> 1.53%. Revenue fine. Watch only.
9. **~Dec 2** - walk elevated budgets back once BF demand stops masking dips.

## Nov 23-24: best day of the run, and three cut calls retracted

| Date | Meta spend | Shopify orders | Shopify rev | **Real ROAS** | AOV |
| --- | --- | --- | --- | --- | --- |
| Nov 20 | `$379` | 24 | `$969.75` | 2.56 | `$35.74` |
| Nov 21 | `$367` | 23 | `$1,098.29` | 2.99 | `$43.52` |
| Nov 22 | `$490` | 23 | `$891.67` | **1.82** | `$34.16` |
| **Nov 23** | **`$399`** | **27** | **`$1,213.34`** | **3.04** | `$40.79` |
| Nov 24 (partial) | `$135` | 8 | `$367.15` | 2.72 | `$42.24` |

**George's refusal to judge on Nov 22 was correct.** It bounced to the best day
of the run on lower spend. Nov 22 also revised up (`$856.81` -> `$891.67`) as
late attributions landed - a second reason not to judge a day the morning after.

### George's changes

- Created `Ad Set 20 Black Friday` (4 ads to test) and `Bid Cap 11/23`
  (`$28` cap, best ad, `$50`/day)
- **S3 - Copy `$150` -> `$180`**, **S3 `$80` -> `$120`** (both ~3 ROAS)
- Kept the `$28` bid cap rather than cutting it
- Started a site-wide sale

### Budget bumps justified, but both are delivery-constrained

Nov 23, before the raise: S3 - Copy **3.09** on `$135.69` of a `$150` budget;
S3 **3.05** on `$86.64` of `$120`. **Neither was hitting its cap**, so the raise
to `$180`/`$120` will not force more spend by itself. Do not read a flat result
as the raise failing. **No further raise to S3 until it actually uses `$120`.**

### George was right on the bid cap

| | Spend | Purch | ROAS |
| --- | --- | --- | --- |
| Nov 21 | `$64.34` | 3 | 1.57 |
| Nov 22 | `$43.80` | 1 | **0.66** |
| Nov 23 | `$38.90` | 3 | **3.64** |

3 days: `$147`, 7 purchases, 1.85 and climbing. I would have cut it on the 0.66.

### Standout: `Ad Set 20 Black Friday`

| | Spend | ATC | Purch | ROAS | CTR |
| --- | --- | --- | --- | --- | --- |
| Nov 23 | `$8.59` | 1 | 0 | - | **6.96%** |
| Nov 24 | `$5.73` | 1 | 1 | **6.61** | **5.21%** |

**5-7% CTR against an account average of 2-3%** - best attention signal seen in
this account. On `$12.50`/day. **Advised `$12.50` -> `$25`.**

### RETRACTION: the Just Released / Reader life / Grid 3 cut calls were wrong

All three produced on Nov 23:

| | Spend | ATC | Purch | ROAS |
| --- | --- | --- | --- | --- |
| Grid 3 | `$7.06` | 3 | 1 | **10.20** |
| Reader life | `$5.87` | 4 | 1 | **5.94** |
| Just Released | `$0` (Nov 24) | **7** | 1 (`$72`) | delayed attribution |

**Just Released converts on a lag** - zero spend Nov 24 but 7 ATCs and a `$72`
purchase attributed from earlier clicks. Same-day numbers were the wrong lens.

**Those cut calls were made on pre-BF economics.** Rising demand lifted ad sets
that looked dead. **Hold all three.**

Lesson to carry: during a demand ramp, raise the bar for cutting, not lower it.
A dead-looking ad set in a rising market may just be lagging.

### Current calls

- **Cut:** Ad Set 17 (`$12.65`, 0 ATC, 0 purch) and Ad Set 18 (`$3.53`, 0, 0).
  The only two with genuinely nothing on Nov 23.
- **Bump:** `Ad Set 20 Black Friday` `$12.50` -> `$25`.
- **Hold:** everything else, including the three retracted above.
- **Watch:** `Bid Cap 11/23` has spent **`$2.03` over two days** on a `$50`
  budget - the same priced-out pattern the last one started with. If still at
  `$1`-`$2`/day tomorrow, raise the cap or it idles all week.

## Nov 22-26: the ceiling, and two failed raises

### The headline finding: revenue is flat at ~`$1,100`/day regardless of spend

| Date | Spend | Orders | Revenue | **Real ROAS** | **Blended CPA** |
| --- | --- | --- | --- | --- | --- |
| Nov 21 | `$367` | 23 | `$1,098` | 2.99 | `$15.96` |
| Nov 22 | `$490` | 23 | `$892` | 1.82 | `$21.30` |
| **Nov 23** | **`$399`** | **27** | **`$1,213`** | **3.04** | **`$14.78`** |
| Nov 24 | `$454` | 26 | `$1,056` | 2.33 | `$17.46` |
| **Nov 25** | **`$601`** | 25 | `$1,122` | **1.87** | **`$24.04`** |

Spend rose 64% (`$367` -> `$601`). Revenue did not move. Versus Nov 23, Nov 25
spent **`$202` more and made `$91` less**, and blended CPA went above the 90-day
average of `$21.27` for the first time this week.

**Current ceiling is around `$400`/day.** Past that the extra money reaches the
same buyers more expensively.

### Both Nov 24 raises failed

**S3 `$120` -> `$200`:**

| | Budget | Spend | Purch | ROAS | CPA |
| --- | --- | --- | --- | --- | --- |
| Nov 24 | `$120` | `$120.52` | **9** | **3.30** | **`$13.39`** |
| Nov 25 | `$200` | `$219.18` | 7 | **1.59** | **`$31.31`** |

An extra `$99` bought **two fewer purchases**.

**Ad Set 20 `$35` -> `$100`:** `$63.64` spent, 1 ATC, **zero purchases**. At
`$35` it was doing 3 purchases at an `$8.22` CPA. The raise reset learning to 0
conversions and it never recovered - two days, `$85`, nothing.

### THE RULE (learned the expensive way)

> **Raise a budget only when the ad set is hitting its cap.**
> Not hitting the cap means budget is not the constraint - delivery is - so a
> raise buys nothing and costs the learning reset.

Nov 24 evidence: S3 spent `$120.52` of `$120` (capped -> raise justified).
Ad Set 20 spent `$24.67` of `$35` (not capped -> raise was wrong).

**Corollary:** keep raises **under ~20-25%** to stay below the significant-edit
threshold that resets learning. This is why the agreed tier rule is "+25% every
3 days" - it was always a reset-avoidance rule, not just a pacing one.

### Cheapest acquisition is in the smallest ad sets

Nov 25:

| | Budget | Spend | Purch | ROAS | **CPA** |
| --- | --- | --- | --- | --- | --- |
| Retargeting | `$15` | `$14.34` | 2 | **8.91** | **`$7.17`** |
| Grid 2 | `$25` | `$27.43` | 3 | **3.38** | **`$9.14`** |
| S3 - Copy | `$180` | `$197.06` | 10 | 2.18 | `$19.71` |
| S3 | `$200` | `$219.18` | 7 | 1.59 | `$31.31` |

Both small ones at or over cap at a third of S3's cost per purchase.

### 90-day benchmarks (Aug 27 - Nov 24)

Ad spend `$22,865.69`. Meta: 938 purchases, `$41,169`, 1.80 ROAS, `$24.38` CPA.
Shopify: **1,075 orders, `$47,053`, 2.06 real ROAS, `$21.27` blended CPA.**
Meta misses **12.7%** of orders over 90 days (wider, ~18-20%, on recent days).

Supporting: AOV `$39.59` · CPC `$0.43` · CTR 2.43% · cost per ATC `$6.29` ·
clicks->order **2.03%** · ATC->order **29.6%** · ~50 clicks and ~3.4 ATCs per
order.

### Other resolved items

- **Just Released passed its ATC test** (threshold was 3+, it got **7** plus a
  purchase at 7.03 on `$10.24`). It converts on a **lag** - same-day numbers
  hid it. The earlier cut call was wrong. Keep.
- **+SHOP paused deliberately** by George, not accidentally. Its lifetime
  ATC->purchase was a normal **22.2%**, so the recent 17 ATC / 0 purchases is a
  *recent* break, consistent with his theory that Facebook changed how Shop
  sends traffic to the site. Revisit in December.
- **Catalog reignition was the right call.** `VARIANT URL All Products Catalog`
  beats +SHOP on every lifetime metric: 97 vs 91 purchases, `$4,581` vs `$3,560`
  revenue, **2.28 vs 1.64 ROAS**, `$20.74` vs `$23.87` CPA, `$0.34` vs `$0.46`
  CPC, 3.68% vs 2.49% CTR - on `$160` less spend.
- **Catalog CBO is starving all three** reignited ad sets (~`$13`/day total
  across them). Either raise that campaign's budget or narrow to VARIANT URL.
- **`Bid Cap 11/23` is dead at `$28`** - four days, ~`$4.37` on a `$50` budget.
  Turn off and revisit in December.
- **Ad Set 17 and 18 cut** (Nov 23).

### Changes made Nov 26

- **S3 `$200` -> `$150`**
- **Ad Set 20 Black Friday `$100` -> `$50`**

Pending suggestions not yet actioned: Grid 2 `$25` -> `$31`, Retargeting `$15`
-> `$19` (both capped, both single-digit CPA, both sized to stay under the
reset threshold).

## Nov 27 (Black Friday) - morning check, 9:11am Chicago

Account timezone is **America/Chicago**. All pacing below is at 38% through the day.

### Nov 26 was the week's worst day

`$511.56` spend · 23 orders · `$918.57` · **1.80 real ROAS** · **`$22.24` CPA**.
Both below the 90-day benchmarks (2.06 / `$21.27`). The budget cuts made that
evening came too late to change the day.

### Nov 27 opened strong

`$83.37` spend · 11 orders · `$424.09` · **5.17 real ROAS** · **`$7.46` CPA** -
about a third of normal acquisition cost. Meta showed 8 purchases / `$317.51`,
missing **27%**.

**Black Friday CPMs landed as expected:** `$19.84` vs ~`$11.70` on Nov 26
(+70%). CPC `$0.73` vs the `$0.43` 90-day average (+70%). But CTR rose too
(2.71% vs 2.43%) and conversion carried the day. Paying more per click, getting
more per click.

### Nothing was capping

| Ad set | Budget | Spent | % used |
| --- | --- | --- | --- |
| BF MC2 | `$15` | `$5.44` | 36% |
| BF Mix | `$25` | `$8.67` | 35% |
| Ad Set 20 BF | `$50` | `$12.82` | 26% |
| BF MC1 | `$25` | `$6.03` | 24% |
| BF Frame | `$25` | `$5.16` | 21% |
| Retargeting | `$15` | `$2.54` | 17% |
| BF Grids | `$25` | `$3.43` | 14% |
| Grid 2 | `$25` | `$3.30` | 13% |
| **S3** | `$150` | `$14.38` | **10%** |
| **S3 - Copy** | `$180` | `$13.57` | **8%** |

S3 and S3 - Copy hold `$330` of the `$535` ABO total and spent `$27.95` between
them. Account-wide: 12.7% of budget at 38% of the clock. **Per THE RULE, no
raise was justified** - delivery, not budget, was the constraint.

### Today's early winners

| Ad set | Spent | Purch | ROAS | CPC | CTR |
| --- | --- | --- | --- | --- | --- |
| **BF MC1** | `$6.03` | **2** | **16.54** | `$0.55` | **5.39%** |
| Retargeting | `$2.54` | 1 | 14.91 | `$0.64` | 4.26% |
| Cozy Mystery Catalog | `$2.80` | 1 | 12.45 | `$0.93` | 1.89% |
| Grid 2 | `$3.30` | 1 | 10.56 | `$0.66` | 4.31% |
| S3 | `$14.38` | 2 | 5.24 | `$0.44` | 2.82% |
| BF Mix | `$8.67` | 1 | 4.02 | `$1.45` | 2.97% |

**BF MC1** is the best new ad set in weeks: `$3.02` CPA, 2 of 2 checkouts
converted. **BF MC2** holds the account's highest CTR (5.66%) at a `$0.60` CPC
with no purchase yet - a working hook, needs room. The catalog reignition is
confirmed paying at 12.45 ROAS.

### `Bid Cap 11/19` ($28) is settled - cut it

| | Spend | Purch | Revenue | ROAS |
| --- | --- | --- | --- | --- |
| Nov 26 | `$44.11` | 1 | `$28.87` | **0.65** |
| Nov 27 | `$3.38` | 0 | - | - |

`$47.49` spent for `$28.87` back. The `$26` -> `$28` raise on Nov 25 did unlock
delivery, which proved the cap was binding - **and the delivery loses money.**
Final answer on that ad set: the cap was never the problem, the ad was.

### THE RULE, second half

> The ~25% ceiling protects **established** ad sets (S3, S3 - Copy, Grid 2,
> Retargeting) that hold accumulated learning. On a **brand-new ad set still in
> early learning** (1-2 lifetime conversions), double the budget freely - there
> is no learning to destroy.

Derived from George raising BF Grids, BF Mix and BF MC1 from `$12.50` to `$25`
(+100%). Normally a reset risk; here it cost nothing, because all three were at
1-2 conversions and already in LEARNING.

### Changes Nov 27

- **BF Grids `$12.50` -> `$25`**
- **BF Mix `$12.50` -> `$25`**
- **BF MC1 `$12.50` -> `$25`**
- BF MC2 at `$15`, BF Frame at `$25` (both new, unchanged today)

### Watch list for the rest of the day

- **BF Frame** - `$15.62` over two days, **zero purchases, `$2.58` CPC** (3.5x
  the account average). Creative isn't earning the click. Cut if no ATC by noon.
- **BF Grids** - 3 ATCs, 0 purchases, `$1.72` CPC. Give it the day.
- **6-8pm Chicago is the decision point.** US Black Friday peaks in the evening;
  that is when caps hit and when a raise actually buys volume.

### Nov 27 intraday - the morning number was inflated

Two snapshots of the same day, 9:11am and 3:34pm Chicago:

| Window | Spend | Orders | Revenue | **Real ROAS** | **CPA** |
| --- | --- | --- | --- | --- | --- |
| Morning (to 9:11am) | `$83.37` | 11 | `$424.09` | **5.09** | **`$7.58`** |
| Afternoon (9:11am-3:34pm) | `$213.77` | 16 | `$560.12` | **2.62** | **`$13.36`** |
| Cumulative to 3:34pm | `$297.14` | 27 | `$984.21` | 3.31 | `$11.01` |

**Lesson for next year: a morning intraday ROAS reads roughly 2x the day's
true rate.** Early orders carry attribution from the previous day's clicks, and
morning auction prices are cheaper. The afternoon window (2.62) is the honest
number; the cumulative figure stays inflated until late evening.

Meta under-reported **41%** today (16 of 27 orders) - far wider than the 12.7%
90-day average, as expected on a high-volume day.

### The one-ad-carries-the-ad-set pattern

Ad-level pull at 3:34pm found **five ads with `$51.95` spent, zero purchases,
and in four cases zero add-to-carts** - each with a sibling in the SAME ad set
converting on less money:

| Ad set | Dead ad | Spend | ATC | CPC | Sibling |
| --- | --- | --- | --- | --- | --- |
| Ad Set 20 BF | `1` | `$12.76` | 0 | `$2.13` | `2` -> 1 purch, 2.33, 6 ATC |
| Grid 2 | `G2.1` | `$10.81` | 0 | `$1.08` | `G2.2` -> 1 purch on `$0.54` |
| BF Grids | `02-06-black-friday` | `$10.72` | 3 | `$1.53` | `02-38_final` -> 1 purch on `$2.56` |
| S3 - Copy | `3.3` | `$9.11` | 0 | `$0.65` | dedupe loss to S3's `3.3` |
| BF Frame | `Black Friday Frame` | `$8.55` | 0 | `$1.43` | `...Frame Clean` -> **6.26 ROAS** on `$6.05` |

17% of the day's spend producing nothing. This confirms George's instinct from
Nov 24 ("there is a ad that is doing better but i think there is another that is
spending most").

**`S3 - Copy`'s `3.3` is auction dedupe again** - same creative as S3's `3.3`,
which took `$69.28` and 4 purchases while the copy took `$9.11` and none. Same
mechanism as the All Stars clones (1,270:1).

**Turning off one ad inside a multi-ad ad set is not a significant edit** and
does not reset the ad set's learning. Safe at any time.

### Ad set standings at 3:34pm

| Ad set | Budget | Spend | % | Purch | ROAS | CPA |
| --- | --- | --- | --- | --- | --- | --- |
| **BF MC1** | `$25` | `$17.33` | 69% | 2 | **5.75** | **`$8.67`** |
| Catalog +SHOP | - | `$10.38` | - | 1 | 3.36 | `$10.38` |
| Grid 2 | `$25` | `$11.35` | 45% | 1 | 3.07 | `$11.35` |
| **BF MC2** | `$15` | `$13.19` | **88%** | 1 | 2.64 | `$13.19` |
| BF Frame | `$25` | `$14.60` | 58% | 1 | 2.59 | `$14.60` |
| Retargeting | `$25` | `$14.82` | 59% | 1 | 2.55 | `$14.82` |
| BF Grids | `$25` | `$14.06` | 56% | 1 | 2.27 | `$14.06` |
| BF Mix | `$25` | `$17.49` | 70% | 1 | 1.99 | `$17.49` |
| S3 | `$150` | `$71.69` | 48% | 4 | 1.96 | `$17.92` |
| Ad Set 20 BF | `$50` | `$30.92` | 62% | 1 | 1.22 | `$30.92` |
| **S3 - Copy** | `$180` | `$62.94` | **35%** | 2 | **1.16** | **`$31.47`** |

BF MC1's result is one ad: **`BF-01-v2`, `$11.95`, 2 purchases, 8.34 ROAS,
7.65% CTR, `$0.41` CPC** - the account's best single ad today.

**Only BF MC2 (88%) is capping.** Recommended `$15` -> `$25`: it meets both
halves of THE RULE (at cap, and new enough that the +67% has no learning to
destroy).

**S3 - Copy's budget was deliberately left alone.** It is the worst ad set and
the biggest budget, but it used 35% of it - so the `$180` is academic, and a cut
would change no real spend while risking a reset on a learning-SUCCESS ad set.
**When an ad set is not spending its budget, the budget number is irrelevant.**

### New campaigns built Nov 27 (George's structure)

- **`BID CAP Campaign BF 11/27`** - CBO, rungs at `$28`, `$30`, `$31`, `$32`
- **`COST CAP Campaign BF 11/27`** - CBO, rungs at `$16`, `$18`, `$20`

Day-one delivery: `$31`->`$2.05`, `$30`->`$0.44`, `$28`->`$0.52`,
**`$32`->`$0`**, and **all three cost caps at `$0`**. Expected during the initial
ramp, but **if the cost caps are still at `$0` tomorrow morning it is a setup
problem, not the market.** The `$32` sitting at zero while the `$31` delivers
also contradicts the CBO-feeds-the-top-rung pattern - worth re-checking.

### AOV is falling fast and it changes the cap math

`$40.65` (Nov 25) -> `$35.41` (Nov 26) -> **`$31.46` (Nov 27)**. Down **23%** in
two days.

Print cost is **fixed per shirt**, not a percentage of price, so margin per
order falls harder than AOV does. At a ~`$15` print+ship cost, margin per order
goes from ~`$25` to ~`$16` - a **36%** cut, not 23%.

**Therefore the acceptable CPA today is LOWER than the 90-day number, not
higher.** The `$32` bid cap and `$20` cost cap tops were both sized against a
`$39.59` AOV and are too loose at `$31.46`. **If this AOV holds through the
weekend: pull the bid cap top rung to `$26-28` and the cost cap top to `$16`.**
Needs George's real COGS to settle.

### Nov 27, 3:45pm - two bumps, with the test pre-registered

Both raised going into the evening peak (George's historically strongest buying
window, and ahead of a 5pm email send).

**Baseline at the moment of the bump** - this is what the later analysis must
measure against:

| | BF MC2 | BF MC1 |
| --- | --- | --- |
| Budget | **`$15` -> `$30`** | **`$25` -> `$40`** |
| Spent | `$13.23` | `$17.74` |
| **Left in tank** | **`$1.77` (88% used)** | **`$7.26` (71% used)** |
| Purchases | 1 | 2 |
| ROAS | 2.63 | **5.62** |
| CTR | **6.44%** | **6.26%** |
| CPC | `$0.53` | `$0.49` |
| ATC | 5 | 1 |
| Initiated checkout | 3 | 3 |
| Learning | early (1 conv) | early (2 conv) |

**Why these two and nothing else:** they were the only ad sets both at 2.5+ ROAS
AND close to their cap. Grid 2 had a better ROAS (3.03) but sat at 46% of
budget - per THE RULE a raise buys nothing there.

### The increment test - judge the new money, not the blended day

Pre-registering the bar so the result cannot be rationalised afterwards. Measure
**only the spend above the baseline** and the purchases above the baseline.

At today's `$31.46` AOV and a ~`$15` print+ship cost, margin per order is
roughly `$16`. So:

| Incremental CPA | Verdict |
| --- | --- |
| **under `$16`** | **good move - repeat this pattern** |
| `$16-20` | marginal - held the line, no gain |
| **over `$20`, or zero incremental purchases** | **bad move - the S3 failure again** |

Worked example: if BF MC1 ends the day at `$38` spend and 3 purchases, the
increment is `$20.26` for 1 purchase = a `$20.26` CPA = marginal.

### Why these raises are not the Nov 24 S3 mistake

S3 **was** capping on Nov 24 (`$120.52` of `$120`) and the raise to `$200` still
failed. So "it is at its cap" is necessary but not sufficient.

**The missing variable is the absolute size of the increment.** S3 took an extra
**`$80`** onto a large, saturated ad set, and the audience that `$80` reached was
far worse than the audience the first `$120` reached. These two bumps add
**`$15` each** to small ad sets still finding their core audience, both with
elite CTR and CPC.

> **THE RULE, third part:** a raise needs the ad set at its cap AND a small
> absolute increment. A `$15` step on a `$25` ad set is not the same risk as an
> `$80` step on a `$120` one, even at the same percentage.

### Still outstanding as of 3:45pm

The five dead ads were **not** turned off yet. They continue to burn through the
evening peak: `1` (Ad Set 20), `G2.1` (Grid 2), `02-06-black-friday` (BF Grids),
`3.3` (S3 - Copy), `Black Friday Frame` (BF Frame) - `$51.95` so far, zero
purchases, four of the five with zero add-to-carts.

### Nov 27, 8:30pm - the verdict on both bumps

**Day totals at 8:30pm: ~`$496` spend · 44 orders · `$1,981.37` ·
real ROAS 3.99 · blended CPA `$11.27`.** Meta showed 26 purchases /
`$1,146.86` (2.31 ROAS), capturing **59%**.

Best day on record by a wide margin:

| | Spend | Orders | Revenue | Real ROAS | CPA |
| --- | --- | --- | --- | --- | --- |
| Nov 25 | `$601` | 25 | `$1,122` | 1.87 | `$24.04` |
| Nov 26 | `$512` | 23 | `$919` | 1.80 | `$22.24` |
| **Nov 27** | **~`$496`** | **44** | **`$1,981`** | **3.99** | **`$11.27`** |

**Revenue +116% on 3% less spend than Nov 26.** The ~`$1,100`/day revenue
ceiling logged on Nov 26 was a demand ceiling, not a structural one - Black
Friday lifted it to `$1,981`. **AOV also recovered to `$39.38`**, so the midday
`$31.46` reading was a trough, not a trend, and the margin warning built on it
was premature.

#### The increment test - result

| | Baseline 3:45pm | At 8:30pm | **Increment** | Verdict |
| --- | --- | --- | --- | --- |
| **BF MC1** `$25`->`$40` | `$17.74`, 2 purch | `$29.05`, **4 purch** | **`$11.31` -> 2 = `$5.66` CPA** | **PASS** (bar was `$16`) |
| **BF MC2** `$15`->`$30` | `$13.23`, 1 purch | `$21.57`, 1 purch | **`$8.34` -> 0** | **FAIL** |

**BF MC1 cleared the bar by 3x.** One ad does all of it: `BF-01-v2` at
`$25.04`, 4 purchases, `$171.43`, **6.85 ROAS, `$0.52` CPC, 5.99% CTR**. Its
sibling `BF-08-v2` has `$4.76` and nothing.

**BF MC2 returned nothing on the new money** - and no new ATCs or checkouts
either (still 5 and 3, unchanged from baseline). Confirms that the raise, not
the market, was the wrong call there. **Note the asymmetry: both ad sets were
capping and both had elite CTR/CPC, yet one paid back 3x and the other zero.**
Capping plus a cheap click does not guarantee the next dollar converts.

#### I was wrong about ad `1` in Ad Set 20

Called it "the worst ad on the account" at 3:34pm on `$12.76`, zero purchases,
zero ATCs, `$2.13` CPC, and put it top of the kill list. **By 8:30pm it had
converted:** `$14.96`, 1 purchase, `$23.91`, **1.60 ROAS**, and CPC fell to
`$1.50`. It produced on `$2.20` of incremental spend.

The error: judging an ad on a midday window in an account that under-reports
41-44% intraday and whose buyers cluster in the evening. **Same mistake as S3 -
Copy on Nov 19.** A zero-purchase ad at midday is not a dead ad.

#### Four of the five kills do hold

| Ad | Ad set | Spend | Purch | ATC | Added since 3:34pm |
| --- | --- | --- | --- | --- | --- |
| `3.3` | S3 - Copy | `$18.84` | **0** | **0** | `$9.73`, nothing |
| `G2.1` | Grid 2 | `$17.22` | **0** | **0** | `$6.41`, nothing |
| `02-06-black-friday` | BF Grids | `$14.83` | **0** | 3 | `$4.11`, nothing |
| `Black Friday Frame` | BF Frame | `$12.61` | **0** | 2 | `$4.06`, 2 ATC |

**`$63.50` with zero purchases.** `Black Friday Frame Clean`, in the same ad
set, has 1 purchase and **4.17 ROAS on `$9.07`**.

#### The dedupe finding is now airtight

The **same creative `3.3`** ran in two ad sets all day:

| Where | Spend | Purchases | ROAS |
| --- | --- | --- | --- |
| **S3 (original)** | **`$123.94`** | **9** | **3.32** |
| S3 - Copy (duplicate) | `$18.84` | **0** | - |

The original took 6.6x the spend and every single purchase. Third confirmation
of the pattern after the All Stars clones (1,270:1).

#### S3 vs S3 - Copy settled

- **S3 / `3.3`: `$123.94`, 9 purchases, `$412.02`, 3.32 ROAS, 15 ATC, 11 IC.**
  It was 1.92 ROAS at 3:45pm and 2.34 at 7:58pm - **it accelerated all evening.**
  Leaving its budget alone was right.
- **S3 - Copy / `3.2`: `$102.83`, 2 purchases, 0.71 ROAS.** The account's single
  biggest waste today. The ad set as a whole: `$115.39` at 0.63.

**Lesson: the two ad sets look identical on paper and differ 5x in result.** The
difference is which ad is inside them, not the ad set settings.

## Nov 27 FINAL and the Nov 28 turn

### Nov 27 closed as the best day on record

**`$628.62` spend · 50 orders · `$2,194.17` · real ROAS 3.49 · CPA `$12.57`.**
Meta: 33 purchases / `$1,427.51` (2.27 ROAS), capturing **66%**.

| | Spend | Orders | Revenue | Real ROAS | CPA |
| --- | --- | --- | --- | --- | --- |
| Nov 23 | `$399` | 27 | `$1,213` | 3.04 | `$14.78` |
| Nov 24 | `$454` | 26 | `$1,056` | 2.33 | `$17.46` |
| Nov 25 | `$601` | 25 | `$1,122` | 1.87 | `$24.04` |
| Nov 26 | `$512` | 23 | `$919` | 1.80 | `$22.24` |
| **Nov 27** | **`$629`** | **50** | **`$2,194`** | **3.49** | **`$12.57`** |

Highest spend ever recorded AND a 3.49 return. **The Nov 26 "ceiling at `$400`/day"
conclusion is formally retired** - it was a demand ceiling, not a structural one.

The last window was weak, though: 8:30pm-midnight took `$132` for 6 orders and
`$213` = **1.61 ROAS**, against the day's 3.49. Late night is his worst window.

### Decision audit

| Decision | Result | Verdict |
| --- | --- | --- |
| **BF MC1 `$25`->`$40`** | `$17.74`/2 -> `$37.36`/5; increment `$19.62` -> 3 = **`$6.54` CPA** | **WIN** |
| **BF MC2 `$15`->`$30`** | `$13.23`/1 -> `$26.20`/3; increment `$12.97` -> 2 = **`$6.49` CPA** | **WIN** |
| S3 held at `$150` | capped at `$155.09`, 10 purch, 2.88; evening `$81.81` -> 6 = `$13.64` | should have raised |
| S3 - Copy not cut | `$162.60` -> `$142.44` = **0.88 ROAS** | should have cut |
| Bid Cap 11/19 kept | `$22.97` -> one `$147` order, **6.40 ROAS** | **George right, I was wrong twice** |

### Three analyst errors, all the same root cause

**1. Called the BF MC2 bump a failure at 8:30pm** (`$8.34`, 0 purchases). It
finished at a **`$6.49` incremental CPA** - statistically identical to MC1's
`$6.54`. Both bumps worked; MC2's purchases simply landed after 8:30pm.

**2. Two of five "dead ad" kill calls were wrong:**

| Ad | At 3:34pm | Final Nov 27 | |
| --- | --- | --- | --- |
| `G2.1` | `$10.81`, 0 purch, 0 ATC | **`$19.85`, 1 purch, `$67.85`, 3.42** | **wrong** |
| `1` (Ad Set 20) | `$12.76`, 0 purch, 0 ATC | **`$15.45`, 1 purch, 1.55, 5 ATC** | **wrong** |
| `3.3` (S3 - Copy) | `$9.11`, 0, 0 ATC | `$24.45`, **0 purch, 0 ATC** | holds |
| `02-06-black-friday` | `$10.72`, 0 | `$16.77`, **0 purch** | holds |
| `Black Friday Frame` | `$8.55`, 0 | `$14.94`, **0 purch** | holds |

**3. Not raising S3 cost volume** - it capped and its evening money converted at
`$13.64`.

> **NEW STANDING RULE: never recommend an ad-level kill on intraday data.**
> Two full closed days minimum. Meta under-reports 34-44% intraday and the big
> baskets arrive late - `G2.1` pulled a `$67.85` order after 8:30pm from an
> apparently dead position. Same error as S3 - Copy on Nov 19 and ad `1` here.

### S3 vs S3 - Copy: the dedupe case closed

The **same creative `3.3`** on Nov 27:

| Where | Spend | Purchases | ROAS |
| --- | --- | --- | --- |
| **S3 (original)** | **`$149.53`** | **10** | **2.99** |
| S3 - Copy (duplicate) | `$24.45` | **0** | - |

S3 - Copy's other ad `3.2` managed 1.05 on `$135.85`. The ad set total:
`$162.60` for `$142.44` - **negative before COGS.**

**So cutting S3 - Copy does not lose the sales; S3 absorbs them.** That is what
the table proves, and it answers the "never stop what is working" objection:
this is not working, and its demand has somewhere better to go.

### Nov 28 - the holiday is over

| | Nov 27 @ 9:11am | **Nov 28 @ 9:44am** |
| --- | --- | --- |
| Spend | `$83.37` | **`$168.39`** |
| Orders | 11 | **11** |
| Revenue | `$424.09` | `$389.65` |
| **Real ROAS** | **5.09** | **2.31** |
| AOV | `$39.27` (full day) | **`$30.36`** |

**Double the spend, same orders, less revenue.** And `$74.32` of the `$168.39`
(44%) went to S3 + S3 - Copy for one purchase.

### Decisions taken Nov 28

1. **S3 - Copy `$180` -> `$60`** and kill its duplicate `3.3` ad. Frees `$120`/day.
2. **Do not replace that budget** - let the ABO total fall `$585` -> `$465`.
   Nov 25 already proved `$601`/day without holiday demand returns only 1.87.
3. **Cozy Mystery Catalog `$20` -> `$25`** - spent `$23.76` on a `$20` budget
   yesterday (over cap) at 2.93 ROAS, and the week's most consistent performer.
4. **Hold BF MC1 (`$50`), BF MC2 (`$30`), S3 (`$150`).** MC1 used only `$37.36`
   of `$50`; S3 is at 25% today vs 49% at the same hour yesterday - do not raise
   into a softer market.
5. **`$32` bid cap rung: two full days, `$0` spend, zero impressions.** Not a
   market problem - a setup problem. Ad likely unattached or in review.

New cap campaigns after two days: cost cap `$20.68` / **0 purchases**; new bid
caps `$13.63` / **0 purchases**. Hold through Monday before judging.

## Nov 28 - the overspend day, and the saturation lesson

**`$760.03` spend (a record) · 39 orders · `$1,750.14` · real ROAS 2.30 ·
CPA `$19.49`.** Meta: 32 purchases / `$1,459.87` (1.92), capturing **82%**.

| | Spend | Orders | Revenue | Real ROAS | CPA |
| --- | --- | --- | --- | --- | --- |
| **Nov 27** | `$628.62` | **50** | **`$2,194.17`** | **3.49** | **`$12.57`** |
| **Nov 28** | **`$760.03`** | 39 | `$1,750.14` | 2.30 | `$19.49` |

**`$131` more spend bought `$444` less revenue and 11 fewer orders.** 2.30 still
beats the 2.06 90-day average, so the day was profitable on average - but the
marginal dollar was waste. Average profitable, margin negative.

### George cut 2 ads in BF MC1. He read a real signal; the diagnosis was budget.

`BF-01-v2` over two closed days:

| Day | MC1 budget | Ad spend | Purch | ROAS | CPA |
| --- | --- | --- | --- | --- | --- |
| Nov 27 | `$50` | `$31.70` | 5 | **6.62** | **`$6.34`** |
| Nov 28 | **`$75`** | **`$70.07`** | 3 | **1.31** | `$23.36` |

MC1 was raised `$50` -> `$75`. The ad's spend went `$31.70` -> `$70.07` (2.2x)
and its ROAS fell 80%.

**This is saturation, not creative fatigue** - the same curve as S3 on Nov 24
(`$120` at 3.30 -> `$200` at 1.59). At `$31`/day the ad reaches buyers who
convert; at `$70`/day it must reach 2.2x the audience and the marginal audience
does not buy.

Combined: `$101.77` -> 8 purchases, `$301.56` = **2.96 ROAS**. Still one of the
account's best assets.

**Consequence of the cut:** MC1 sat at `$75` today with its engine off -
`$20.32` spent, **zero purchases, zero ATC**. Budget flowed to the weak ads
(`BF-08-v2`: `$4.87`, nothing, on Nov 27).

> **Recommendation: restore `BF-01-v2` and cut MC1 to `$35`** - the condition
> under which it returned 6.62.

> **FOURTH PART OF THE RULE: when a single-ad ad set's ROAS collapses right
> after a budget raise, suspect saturation before fatigue.** Check the ad's
> own spend across the two days. If its spend roughly doubled, lower the budget
> and keep the ad; do not kill a proven creative for a budget mistake.

### The S3 - Copy cut recommendation was wrong

| | Nov 27 | Nov 28 |
| --- | --- | --- |
| S3 | `$155.09`, 10 purch, **2.88** | `$151.26`, 6 purch, **1.63** |
| S3 - Copy | `$162.60`, 4 purch, **0.88** | `$153.25`, 6 purch, **1.43** |

Main ads on Nov 28: S3's `3.3` at **1.68**, S3 - Copy's `3.2` at **1.68** -
identical. The "dedupe dooms S3 - Copy" argument rested on one bad day;
S3 - Copy recovered while S3 declined. George only cut it to `$150`, not `$60`,
which was the better call.

**What does hold:** S3 - Copy's **duplicate `3.3`** is dead over two full days -
`$44.69`, **zero purchases, zero ATC**.

**The actual problem is the pair:** `$304.51` (40% of the day) for 12 purchases
= **`$25.38` CPA at 1.53 combined ROAS.** Both now sit below breakeven.

### Nov 28 winners

| | Spend | Purch | ROAS |
| --- | --- | --- | --- |
| **`$20` cost cap** | `$21.69` | 3 | **7.16** |
| **Just Released** | `$22.65` | 2 | **5.51** (19 ATC, over its `$15` cap) |
| Retargeting | `$20.93` | 1 | 4.30 |
| **$28 (11/19)** | `$29.60` | 2 | **3.13** |
| Ad Set 20 | `$39.28` | 3 | 3.10 |
| Scaling Campaign (reactivated) | `$44.32` | 2 | 2.40 |

**The cost cap prediction was wrong.** I said cost cap was structurally the
worse tool and to expect 1.8-1.9. It delivered **7.16** on Nov 28 and **3.21**
today. The `$20` rung took 96% of its CBO, as predicted - but the result was the
opposite of forecast.

**Ad `1` in Ad Set 20 - a kill recommendation three times over - did `$8.85` ->
2 purchases, `$86.76`, 9.80 ROAS.** Best ad in that ad set.

**`$28` (Bid Cap 11/19) third consecutive strong day.** The twice-repeated kill
recommendation was wrong; George's refusal was right.

### The bid cap question is answered: `$31` loses money

The `$31` rung finally delivered - `$38.84`, 1 purchase, **0.90 ROAS**. This
confirms the Nov 27 projection that caps above ~`$30` run underwater at this
AOV. CBO funnelled into the top rung exactly as predicted. **Drop the `$31`
rung** and let `$30`/`$28` take the budget.

### Nov 28 zero-purchase spend

`$31` cap `$38.84` (0.90) · BF MC2 `$27.96` (**0**, was 3.99 Friday, CPC
`$0.56`->`$1.55`) · BF Grids `$23.45` (**0**, 7 ATC) · Grid 2 `$21.94` (**0**) ·
BF Frame `$18.83` (**0**, George paused the campaign - correct).
**`$131` for one purchase.**

### Decisions Nov 29 (~`$190`/day cut)

| Ad set | From | To | Why |
| --- | --- | --- | --- |
| **BF MC1** | `$75` | **`$35`** | + restore `BF-01-v2` |
| **S3** | `$150` | **`$110`** | 2.88 -> 1.63 |
| **S3 - Copy** | `$150` | **`$110`** | + kill duplicate `3.3` |
| **BF MC2** | `$30` | **`$12.50`** | `$27.96` for zero |
| **Grid 2** | `$25` | **`$12.50`** | `$21.94` for zero |
| **BF Grids** | `$25` | **`$12.50`** | `$23.45` for zero, two days |
| **`$31` rung** | - | **drop** | 0.90 ROAS |

**One raise: cost cap campaign `$20` -> `$30`** - the only thing both capping
and performing (7.16 then 3.21).

**No ABO raises.** At 41% of the day nothing was near its cap (Just Released
`$5.10`/`$15`, Retargeting `$11.26`/`$25`). Today tracking 1.87 real ROAS on
`$181` - below the 2.06 average.

## Nov 29, 9:46-10:21am - George's 14 changes (from the Meta activity log)

Pulled from `ads_account_get_activity_logs`, all by George via Power Editor.

| Time | Object | Change |
| --- | --- | --- |
| 9:46 | **BF MC1** | paused ads `BF-01-v2` and `BF-08-v2` |
| 9:58 | **Cozy Mystery Catalog** | budget `$30` -> **`$25`** |
| 10:01 | **Scaling Campaign** | paused ad `...098746577` |
| 10:02 | **Scaling Campaign** | paused ad `...484746577` |
| 10:02 | **Scaling Campaign** | budget `$50` -> **`$25`** |
| 10:05 | **COST CAP BF 11/27** | budget `$25` -> **`$75`** |
| 10:06 | **BID CAP BF 11/27** | **campaign OFF** (was `$50`) |
| 10:11 | **Ad Set 26** | paused ads `80_Navy` and `77_Black` |
| 10:17 | **Just Released** | budget `$15` -> **`$25`** |
| 10:19 | **BF MC2** | budget `$30` -> `$15`, paused ad `BF-14-v2` |
| 10:20 | **BF MC2** | budget `$15` -> **`$20`** |
| 10:21 | **BF MC1** | budget `$75` -> **`$40`** |

Note: George recalled Scaling as `$75` -> `$25`; the log records **`$50` -> `$25`**.
`BID CAP BF 11/27` (the new 11/27 campaign) is the one turned off - **`Bid Cap
11/19` is a different campaign and remains active**, correctly, after three
strong days.

### Budget arithmetic

| Cuts | | Raises | |
| --- | --- | --- | --- |
| BID CAP campaign off | **-`$50`** | COST CAP `$25`->`$75` | **+`$50`** |
| BF MC1 `$75`->`$40` | -`$35` | Just Released `$15`->`$25` | +`$10` |
| Scaling `$50`->`$25` | -`$25` | | |
| BF MC2 `$30`->`$20` | -`$10` | | |
| Catalog `$30`->`$25` | -`$5` | | |
| **Total** | **-`$125`** | **Total** | **+`$60`** |

**Net budget freed: `$65`/day. Net spend effect: ~`-$118`/day**, because several
cut ad sets were over-delivering their budgets on Nov 28 (BID CAP `$49.93`,
Scaling `$44.32`, Catalog `$30.90`) and the paused ads stop their ad sets
spending at all. Expected landing: ~`$640`/day from Nov 28's `$760`.

### Four flags raised

**1. BF MC1 holds `$40` with no working ad.** Both named ads paused at 9:46,
budget set to `$40` at 10:21. `$40` is the right number - it is roughly the
`$35` the saturation analysis called for - but with `BF-01-v2` off the budget
idles or feeds an unproven ad. **Recommendation: restore `BF-01-v2`.** Two-day
combined: `$101.77`, 8 purchases, `$301.56`, **2.96 ROAS**.

**2. BF MC2 holds `$20` with `BF-14-v2` paused.** Here the ad cut is sound -
its spend barely moved (`$24.84` -> `$27.84`) while ROAS went 4.21 -> 0, so this
is genuine decay, not saturation. But the `$20` has nothing to spend on.
**Set MC2 to `$0` or pause the ad set.**

**3. The Scaling ad cuts came out inverted** against the stated intent ("turned
off the 2 that were not performing and had high cpc"). Nov 28 actuals:

| Ad | CPC | ROAS | Action |
| --- | --- | --- | --- |
| `...744746577` | **`$1.25`** | 3.02 | **kept** |
| `...484746577` | `$0.75` | **0** | cut - correct |
| `...098746577` | `$0.75` | **3.59** | **cut - was performing** |

The highest-CPC ad was kept and a 3.59-ROAS ad was cut. **Recommend restoring
`...098746577`.**

**4. COST CAP `$25` -> `$75` (+200%) is the riskiest change.** Evidence base is
one full day (7.16) plus a partial (3.21). Historically his cost caps **overshoot
target by 105-130%**, so a `$20` target lands at `$21-26` CPA; at `$75`/day that
implies ~1.3-1.5 ROAS if it scales linearly. `$30` was the recommendation.
**Check the same evening, not the next morning - step back to `$40` if CPA
passes `$22`.**

Also noted: **Just Released `$15` -> `$25` is +67% on an ad set whose log entry
carries `last_learning_exit`** - it had exited learning, so this size of raise
risks a reset. Justified on performance (5.51 ROAS on `$22.65`, over its `$15`
cap); `$20` would have been the safer step. Watch for a learning reset.

### CORRECTION to flag 3 above - the Scaling ad cuts were right

The "inverted cuts" criticism was **wrong**. It judged the two paused ads on
**Nov 28 closed-day ROAS**; George judged them on **Nov 29 live allocation**,
which is the figure that governs where the next dollar goes in a CBO.

Nov 29 at ~10am, Scaling Campaign ad level:

| Ad | Status | Spend today | Impr | Clicks | ATC |
| --- | --- | --- | --- | --- | --- |
| `...098746577` | paused by George | **`$11.32`** | 891 | 4 | **0** |
| `...484746577` | paused by George | **`$6.72`** | 517 | 2 | **0** |
| `...744746577` | kept | **`$0.54`** | 36 | 0 | 0 |
| `...221446746577` | kept | `$0.17` | 10 | 0 | 0 |

**`$18.04` was going into two ads with zero add-to-carts while the ad that made
the previous day's sales (3.02 ROAS) received `$0.54`.**

> **In a CBO there are no ad-level budgets, so pausing the budget-hogging ads is
> the ONLY lever to redirect spend to a specific ad.** This is the same
> concentration mechanism documented at ad-set level (89-96% to one ad set in
> all four legacy bid cap campaigns), applied one level down.

> **Which number to use for which question:** yesterday's ROAS tells you which
> ad **converted**. Today's spend share tells you where the **next dollar**
> goes. Allocation decisions need the second; this log used the first and got it
> wrong.

**Caveat on reading the result:** the campaign was cut `$50` -> `$25` in the same
session and `$18.75` was already spent, leaving `...744746577` only ~`$6.25` of
headroom for the rest of Nov 29. **Judge this tomorrow on a full `$25` day.** If
it is still starved with only one competing ad, the cause is that ad's own
auction performance, not the allocation.

## Nov 29 (Sun) FINAL and the Cyber Monday open

**`$783.59` spend (new record) · 53 orders · `$2,151.32` · real ROAS 2.75 ·
CPA `$14.78`.** Meta: 45 purchases / `$1,852.46` (2.36), capturing **85%**.

| | Spend | Orders | Revenue | Real ROAS | CPA |
| --- | --- | --- | --- | --- | --- |
| Nov 27 (Fri) | `$629` | 50 | `$2,194` | 3.49 | `$12.57` |
| Nov 28 (Sat) | `$760` | 39 | `$1,750` | 2.30 | `$19.49` |
| **Nov 29 (Sun)** | **`$784`** | **53** | **`$2,151`** | **2.75** | **`$14.78`** |

Highest order count of the week, and better than Saturday on every measure
despite `$24` more spend.

### THE KEY FINDING: S3 and S3 - Copy swapped places completely

| | Nov 27 | Nov 28 | **Nov 29** |
| --- | --- | --- | --- |
| **S3 - Copy** | 0.88 | 1.43 | **4.08** - 15 purch, `$634.07` |
| **S3** | 2.88 | 1.63 | **1.32** - 5 purch |

S3 - Copy was the account's best ad set on Nov 29: `$155.25`, **15 purchases**,
23 ATC, 23 checkouts, `$0.53` CPC, `$8.22` CPM.

**No changes were made to either ad set between Nov 27 and Nov 29.** Same
creative family, same `$150` budget, and they inverted.

> **STANDING RULE: at this spend level the account's day-level ROAS is
> noise-dominated. S3 and S3 - Copy cannot be judged on one day, and probably
> not on two.** A 0.88 and a 4.08 from the same ad set three days apart is the
> proof. Judge the big ad sets on 3-5 day rolling windows only.

### Third strike on cut recommendations

| Thing I said to cut | George's call | What happened |
| --- | --- | --- |
| `Bid Cap 11/19` ($28) | kept | 6.40, 3.13, **3.94** - three strong days |
| Ad `1` (Ad Set 20) | kept | reached **9.80 ROAS** |
| **S3 - Copy** | kept at `$150` | **4.08, best ad set on Nov 29** |

All three were called on one or two bad days. George's "I never stop what is
working" instinct has now beaten the analysis three times. **Weight his
reluctance heavily on anything with a prior good day.**

### The cost cap raise worked - another wrong forecast

George's `$25` -> `$75` (+200%), flagged as the riskiest change of Nov 29:

| Rung | Spend | Purch | ROAS |
| --- | --- | --- | --- |
| **`$20`** | `$34.13` | 4 | **6.43** |
| `$18` | `$25.98` | 1 | 1.42 |
| **`$16`** | `$5.99` | 1 | **5.09** |
| **Campaign** | **`$66.10`** | **6** | **4.34** |

Projection was 1.3-1.5; it returned **4.34** on 88% of the new budget. It also
spread across all three rungs rather than concentrating 96% into the top one, so
**the top-rung concentration pattern is not universal for cost cap CBOs.**

**BF MC2 at `$20` returned 6.96 on `$26.65`** - the recommendation had been to
take it to `$0`.

### Nov 29 zero-purchase spend

Ad Set 20 **`$58.20`** (2 ATC) · BF Grids `$30.31` · Grid 2 `$26.64` ·
BF Mix `$25.56` (10 ATC) · Ad Set 26 `$16.89` · Ad Set 27 `$13.67`.
**`$171.27` = 22% of the day for nothing.**

**Caveat: six budgets were changed mid-day on Nov 29**, so spend-vs-budget
readings for that date are unreliable (MC1 shows `$56.53` on a `$40` budget only
because the day opened at `$75`). Use the following day's pacing instead.

### Nov 30 (Cyber Monday) open - genuinely slower

`$127.72` spent by 9:48am · **4 orders · `$133.45` · 1.04 real ROAS.**

| | Spend | Orders | Revenue | ROAS |
| --- | --- | --- | --- | --- |
| Nov 27 @ 9:11 | `$83` | 11 | `$424` | 5.09 |
| Nov 28 @ 9:44 | `$168` | 11 | `$390` | 2.31 |
| Nov 29 @ 9:57 | `$181` | 8 | `$339` | 1.87 |
| **Nov 30 @ 9:48** | `$128` | **4** | **`$133`** | **1.04** |

16-22% of a day's revenue has landed by this hour all week, which projects today
to **`$600-830`** against spend pacing to ~`$550-650` - about **1.0-1.5 ROAS**,
the worst day in a week.

**Not acted on, for two reasons:** Cyber Monday is normally the largest online
day of the year, and his Mondays are not weak (Nov 23: 27 orders, `$1,213`,
3.04). Morning ROAS also understated the full day on both Nov 28 and Nov 29.

> **Checkpoint set: by 2pm Chicago, ~15 orders / ~`$550`** is the pace for a
> `$1,500` day. Materially below that means the Cyber Monday lift is not coming,
> and the cuts happen then.

### Recommendations Nov 30

**Cut (two closed days, zero purchases each):** BF Grids `$25` -> `$0`
(`$53.76`, 0) · Grid 2 `$25` -> `$0` (`$48.58`, 0).

**Halve:** Ad Set 20 `$50` -> `$25` - biggest single waste yesterday (`$58.20`,
0) but did 3.10 on Nov 28, so it fails the two-bad-days test for a full cut.

**Raise:** cost cap campaign `$75` -> `$90` (4.34 on 88% of budget) ·
BF MC2 `$20` -> `$26` (6.96 on `$26.65`).

**Hold:** BF MC1 at `$40` - its 2.56 came on `$56.53` inflated by the `$75`
morning, so it is untested at a clean `$40`.

## Nov 30 (Cyber Monday) and the six-for-six doubling finding

**`$768.54` spend · 42 orders · `$1,823.62` · real ROAS 2.37 · CPA `$18.30`.**
Meta: 28 purchases / `$1,080.86` (1.41), capturing **67%**.

| | Spend | Orders | Revenue | Real ROAS | CPA |
| --- | --- | --- | --- | --- | --- |
| Nov 27 (Fri) | `$629` | 50 | `$2,194` | 3.49 | `$12.57` |
| Nov 28 (Sat) | `$760` | 39 | `$1,750` | 2.30 | `$19.49` |
| Nov 29 (Sun) | `$784` | 53 | `$2,151` | 2.75 | `$14.78` |
| **Nov 30 (Mon)** | **`$769`** | 42 | `$1,824` | 2.37 | `$18.30` |

**George's Cyber Monday call was right.** At 9:48am the day read 4 orders /
`$133.45` / 1.04 ROAS and the projection was `$600-830`. It finished at 42
orders / `$1,823.62`. The 2pm checkpoint (15 orders) was the correct instrument;
the morning projection was not.

### The four Nov 30 changes, measured

All made 11:59am-12:17pm, so roughly half the day ran under the new settings.

| Change | Before | After | Verdict |
| --- | --- | --- | --- |
| **Cost cap `$75`->`$150`** | `$66.10` -> 6 purch, **4.34** | `$122.53` -> 3 purch, **0.88** | **FAILED** |
| **Scaling `$50`->`$100`** | `$52.30` -> 3 purch, **2.26** | `$102.14` -> 2 purch, **0.71** | **FAILED** |
| **Catalog `$25`->`$50`** | `$33.63` -> 3 purch, **3.79** | `$43.32` -> 1 purch, **0.80** | **FAILED** |
| **BF MC1 `$40`->`$20`** | `$56.53` -> 4 purch, **2.56** | `$18.24` -> 2 purch, **3.82** | **WORKED** |

**The three doublings added ~`$116` of spend and bought 6 FEWER purchases** -
that accounts for the entire Sunday-to-Monday decline (2.75 -> 2.37). The single
cut improved its ad set 49%.

Cost cap by rung makes it unmistakable:

| Rung | Nov 29 | Nov 30 |
| --- | --- | --- |
| `$20` | `$34.13` -> 4 purch, **6.43** | `$62.05` -> 2 purch, **1.18** |
| `$18` | `$25.98` -> 1 purch, 1.42 | `$55.00` -> 1 purch, **0.63** |

### SIX FOR SIX: every doubling on this account has failed

| Date | Change | Result |
| --- | --- | --- |
| Nov 24 | S3 `$120`->`$200` | 3.30 -> 1.59 |
| Nov 24 | Ad Set 20 `$35`->`$100` | 3 purchases -> 0 |
| Nov 28 | MC1 `$50`->`$75` | BF-01-v2 6.62 -> 1.31 |
| Nov 30 | Cost cap `$75`->`$150` | 4.34 -> 0.88 |
| Nov 30 | Catalog `$25`->`$50` | 3.79 -> 0.80 |
| Nov 30 | Scaling `$50`->`$100` | 2.26 -> 0.71 |

Against which: every **`$15` step** worked (BF MC2 `$15`->`$30`, MC1
`$25`->`$40`, both ~`$6.50` incremental CPA), and **every cut improved the thing
it cut** (MC1 `$40`->`$20` -> 3.82; S3 - Copy held at `$150` -> 4.08).

> **THE SPEND CEILING.** Each ad set has a daily spend level at which its
> audience runs out. Observed brackets: **cost cap between `$66` and `$123`**,
> **BF-01-v2 between `$31` and `$70`**, **catalog around `$34`**. A doubling
> jumps straight past the ceiling and cannot tell you where it was. **Raise only
> in steps small enough to walk back, and measure the increment, not the day.**

### S3 vs S3 - Copy: the noise rule confirmed

Four-day windows (Nov 27-30):

| | Spend | Purch | ROAS | CPA |
| --- | --- | --- | --- | --- |
| **S3** | `$585.38` | 29 | **1.95** | `$20.19` |
| **S3 - Copy** | `$629.65` | 31 | **1.94** | `$20.31` |

**Statistically identical**, while their daily figures ranged 0.88 to 4.08.
Treat them as one unit. Together they are **40% of account spend returning
1.94** - above breakeven, and the weakest major block.

### Fourth strike: Grid 2

Recommended for a cut after two zero days (Nov 28 `$21.94`/0, Nov 29
`$26.64`/0). On Nov 30 it did **3.62 ROAS on `$24.84`** off a single `$89.97`
basket. George kept it.

Running tally of cut recommendations George declined and was right about:
**`Bid Cap 11/19`, ad `1` (Ad Set 20), S3 - Copy, Grid 2.**

### Dec 1 open - healthy

`$244.56` by 10:48am · **15 orders · `$550.58` · real ROAS 2.25 · CPA `$16.30`.**
Far better than Nov 30's same-hour 4 orders / 1.04. Catalog recovered (3.42),
Scaling fine (2.31), **cost cap bad for a second day (`$53.25`, 1 purchase,
0.54).**

### Decisions Dec 1 (~`$200`/day freed)

| | From | To | Why |
| --- | --- | --- | --- |
| **Cost cap campaign** | `$150` | **`$75`** | two days at `$150`: `$175.78` -> `$137.09` |
| **Scaling** | `$100` | **`$50`** | 0.71 at `$100` vs 2.26-2.31 at `$50` |
| **Catalog** | `$50` | **`$35`** | 3.79 at `$34` spend; 1.59 across both `$50` days |
| **S3** | `$150` | **`$120`** | -20%, under reset threshold |
| **S3 - Copy** | `$150` | **`$120`** | same; the pair is 40% of spend at 1.94 |
| **Ad Set 26** | `$12.50` | **pause** | three closed days, `$38.95`, zero purchases, zero ATC |

**Restore BF MC1 at `$20`.** It was paused immediately after the `$20` cut
proved itself at 3.82 - the cut was the fix, so the ad set should not have gone
with it.

**Hold:** Grid 2 `$25` (3.62) · Just Released `$25` (2.61) · BF Mix `$25` (2.31)
· Retargeting `$25` (1.28, marginal) · Ad Set 27 `$12.50` (mixed: 0, 2.22, 0).

## Dec 1 - the S3-Copy scaling experiment: analysis and design

George's changes today: cost caps `$150` -> `$100`; Scaling and Cozy Mystery
Catalog kept (good ROAS today); **BF Mix turned off** (Black Friday-specific,
fine Nov 30 but bad CPC/CTR today). Then proposed **doubling S3 - Copy
`$150` -> `$300`** as a deliberate ceiling experiment.

### His premise on the ad is correct

Lifetime, ad level:

| Ad | Ad set | Created | Spend | Purch | **ROAS** | CPA | Engagement | Reactions | Comments | Saves |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **`3.2`** | S3 - Copy | Oct 29 | **`$3,380`** | **181** | **2.18** | `$18.67` | **5,877** | **1,700** | 58 | **63** |
| `3.3` | S3 | Sep 29 | `$2,566` | 137 | 2.12 | `$18.73` | 4,541 | 1,493 | **79** | 49 |

`3.2` edges it on ROAS, and the stronger point George did not make: **it absorbed
`$3,380` in 33 days (`$102`/day) vs `3.3`'s `$2,566` in 63 days (`$41`/day)** -
2.5x the demonstrated daily volume tolerance at a slightly better return. His
engagement claim checks out.

**It is genuinely capping:** `$162.60`, `$153.25`, `$155.25`, `$158.55` against a
`$150` budget - 105% average.

### But on 7 days it ranks 10th of 12

Nov 24-30 by ad set:

| Ad set | Spend | Purch | **ROAS** | CPA | Budget |
| --- | --- | --- | --- | --- | --- |
| **`$20` cost cap** | `$131` | 9 | **3.42** | **`$14.56`** | CBO |
| **BF MC1** | `$192` | 15 | **3.16** | **`$12.77`** | **PAUSED** |
| **BF MC2** | `$96` | 7 | **3.03** | `$13.68` | **PAUSED** |
| **Just Released** | `$109` | 6 | **2.96** | `$18.16` | `$25` |
| Retargeting | `$150` | 7 | 2.42 | `$21.37` | `$25` |
| Catalog | `$173` | 9 | 2.07 | `$19.24` | CBO |
| $28 (11/19) | `$204` | 8 | 2.05 | `$25.48` | CBO |
| S3 | `$1,053` | 52 | 2.02 | `$20.25` | `$150` |
| Grid 2 | `$172` | 7 | 1.86 | `$24.59` | `$25` |
| **S3 - Copy** | **`$1,152`** | 53 | **1.85** | `$21.73` | `$150` |
| Scaling | `$199` | 7 | 1.50 | `$28.40` | CBO |
| Ad Set 20 | `$320` | 12 | 1.41 | `$26.64` | PAUSED |

**S3 - Copy is the highest-VOLUME ad set, not the highest-PERFORMING one**, and
S3 actually beat it last week (2.02 vs 1.85). Both decayed from their 2.12-2.18
lifetime figures.

At 1.85 against a ~`$22-24` breakeven CPA there is **almost no headroom** - a 30%
drop on the increment (the mildest of the six measured drops) puts the new money
underwater immediately.

### Recommended design changes

**1. `$250`, not `$300`, and take S3 to `$50` - net spend unchanged.** The pair is
`$300`/day today at ~1.94 combined. `$250` + `$50` tests "can one ad set do what
two do?" at **zero added exposure**; George's version takes the pair to `$450`,
adding `$150`/day of exposure to a 1.85 ad set.

**2. The two cannibalize each other.** `3.2` and `3.3` chase the same broad
audience and only one ad serves per auction. **Proof inside S3 - Copy itself: its
duplicate `3.3` ad has `$205` lifetime at 2.84 ROAS - better than either main ad -
because the original starved it.** Part of a `$300` budget would reach people S3
already reaches, which is cannibalization, not incremental volume, and it makes
the result unreadable.

**3. Three days minimum before judging.** S3 - Copy ran 0.88 -> 1.43 -> 4.08 ->
1.41 on four consecutive days with no changes. **A one-day read is worthless in
both directions** - 0.9 on day one would kill a working test; 4.0 would invite
scaling into a cliff. This is the largest risk to the experiment: misreading, not
the money.

### Pre-registered bar (AOV on these orders is ~`$40`)

| Incremental CPA over 3 days | Verdict |
| --- | --- |
| **Under `$22`** | absorbs the money - go further |
| `$22-28` | held the line, no gain - revert |
| **Over `$28`** | ceiling found - revert, and the location is now known |

**Baseline to measure against: `$150` budget, ~`$157` actual daily spend,
7-day 1.85 ROAS / `$21.73` CPA, 53 purchases on `$1,152`.**

### The other candidate - a different question

For **volume absorption**, S3 - Copy is the only valid pick; everything else is a
`$20-25` ad set and a 12x jump is meaningless.

But for **"where should the next `$100` go"**: **BF MC1 (3.16, `$12.77` CPA) and
BF MC2 (3.03, `$13.68`) are both switched OFF.** They are the two cheapest
acquisition engines of the last week - roughly **40% cheaper per purchase than
S3 - Copy** - sitting at `$0`. MC1 proved itself at `$20` on Nov 30 (3.82 on
`$18.24`) immediately before being paused.

**Recommendation: restore both at `$20`, step to `$30` if they hold.** `$40-60`/day
into 3.0+ ROAS rather than 1.85. It does not answer the ceiling question, but it
is the better money and the two actions are independent.

### CORRECTION - BF MC1 / BF MC2 recommendation withdrawn

The recommendation to restore BF MC1 and BF MC2 was **wrong**. George: *"those
were black friday specific campaign and black friday is gone."* Correct - they
run offer-expired creative, so their 7-day ROAS is an average over a window in
which the promotion was live. Scaling them into December would buy a promotion
that no longer exists.

The whole BF cohort is decaying together, which confirms it:

| | Peak | After |
| --- | --- | --- |
| BF MC2 | **6.96** (Nov 29) | **0** on `$6.12` (Nov 30) |
| BF Mix | 2.31 (Nov 30) | bad CPC/CTR Dec 1 - George turned it off |
| BF Grids | - | dead four days |
| BF Frame | - | dead, campaign paused |
| BF MC1 | 3.82 (Nov 30) | last good day was still inside Cyber Monday |

> **RULE: never rank an offer-specific ad set on a window that contains the
> offer.** Its ROAS measures the promotion, not the creative. Check an ad set's
> naming and offer framing before treating a high ROAS as evergreen.

**The one salvageable finding:** `BF-01-v2` and `BF-14-v2` posted **5.65% and
6.04% CTR at `$0.48-0.53` CPC** - the highest CTR of any ads in the account
(average 2.43%). Whether that came from the Black Friday offer or from the
design itself is untested. **Worth rebuilding those two designs without the
Black Friday framing** to find out; if the CTR holds, the format transfers.

### Revised answer: where the next `$100` goes

Excluding the BF cohort, the evergreen performers:

| Ad set | 7-day ROAS | CPA | Budget | Capping? |
| --- | --- | --- | --- | --- |
| **`$20` cost cap** | **3.42** | **`$14.56`** | CBO, cut to `$100` today | was, at `$75` |
| **Just Released** | **2.96** | `$18.16` | **`$25`** | **yes - `$22.65`, `$26.50`, `$26.05`** |
| Retargeting | 2.42 | `$21.37` | `$25` | no |
| Catalog | 2.07 | `$19.24` | CBO `$50` | yes |

**Recommendation: Just Released `$25` -> `$32`.** Evergreen by construction (it
advertises whatever is new), has beaten its cap three days running, and is the
best non-BF non-CBO ad set in the account. Small increment, consistent with every
raise that has worked.

**Leave the cost cap at `$100`** - it was just walked back from the `$150` that
broke it; let `$100` prove itself for a few days first.

**Plan for Dec 1: the S3 - Copy ceiling test at `$250` with S3 at `$50`, plus
Just Released to `$32`. Nothing else earns new money.**

## Dec 1 - the attribution gap diagnosed

George: *"facebook is not attribuiting purchases. Yesterday I had 42 purchases and
facebook only shows 28."*

### The tracking setup is already near-optimal

Pixel/dataset `506614892042719` ("Booked Away's pixel"), Purchase event:

| Metric | Value |
| --- | --- |
| **Event Match Quality** | **8.9 / 10** |
| CAPI event coverage | **100%** |
| Upload frequency | hourly |
| Email coverage | 98.7% |
| external_id / zip / city / state / country | 100% |
| First-party cookies | enabled |
| **CAPI uplift (ACR)** | **+47.1% vs pixel alone** |

**There is no meaningful technical win left on the pixel side.** Conversions API
is running server-side at full coverage and already recovers nearly half again
what the browser pixel catches. Do not spend time hunting a setup fix.

### ROOT CAUSE: `fbc` coverage is 66.2%

`fbc` is the click ID Meta writes when someone clicks an ad - the strongest
attribution link, tying a purchase to a specific ad click.

> **`fbc` coverage on Purchase = 66.2%. Meta captured 28 of 42 orders = 66.7%.**
> **The missing attribution IS the missing click ID.**

Why a third arrive without it: the buyer clicked, then returned later by typed
URL / email / search and the `fbclid` was gone; in-app browsers strip URL
parameters; `_fbc` expires at 90 days; some bought after only seeing the ad.

**None of this is fixable.** Meta will structurally show ~two-thirds of orders.

### THE FIX: ad-level UTMs

George already passes **`utm_campaign={{campaign.id}}`**, which is why Shopify
can attribute to campaigns. The addition:

```
utm_content={{ad.id}}&utm_term={{adset.id}}
```

Recorded **server-side at order creation**, so it survives cookie loss entirely.
This is what makes "was it cost caps or S3 - Copy?" answerable in Shopify at ad
set and ad level. **Campaign-level-only UTMs are exactly why S3 and S3 - Copy
cannot be separated today - they share the Testing Campaign.**

### Independent Shopify read, last 7 days (no Meta pixel involved)

| Campaign | Sessions | **Conv. rate** | Checkouts |
| --- | --- | --- | --- |
| Klaviyo (email) | 72 | **9.72%** | 7 |
| (direct / no UTM) | 1,198 | **8.43%** | 101 |
| **COST CAP BF 11/27** | 189 | **4.76%** | 9 |
| Discovery (Just Released) | 63 | **4.76%** | 3 |
| Scaling Campaign | 136 | 4.41% | 6 |
| Retargeting | 116 | 4.31% | 5 |
| Testing Campaign (S3 + S3 - Copy) | 3,100 | 3.74% | 116 |
| **Cozy Mystery Catalog** | 199 | **1.01%** | 2 |
| **Bid Cap 11/19** | 230 | **0.87%** | 2 |

**George's suspicion about the cost caps is CONFIRMED by data Meta never
touched** - 4.76% conversion vs the Testing Campaign's 3.74%, 27% better.

**Two surprises cutting the other way:** Cozy Mystery Catalog (1.01%) and
Bid Cap 11/19 (0.87%) are the worst on the list, despite Meta crediting them
2.07 and 2.05 ROAS. Expected bias - **catalog and retargeting audiences are
returning visitors who keep their cookies, so Meta OVER-credits them relative to
cold prospecting.** Treat those two ROAS figures with suspicion.

### The dark-chocolate method: right idea, undercounts ~9x

Murder Capital T-Shirt by colour, last 2 days:

| Colour | Units |
| --- | --- |
| **Navy** | **56** |
| Charcoal | 7 |
| **Dark Chocolate** | **6** |
| Black | 5 |

Murder Capital is **74 of 91 units - 81% of current revenue.** But Navy outsells
Dark Chocolate **9:1 on the same design**: buyers see the dark-chocolate ad and
pick navy on the product page. **So counting dark-chocolate orders undercounts
that ad roughly 9x.** And `Grid 2 - Murder Capital` runs the same design, so
even design-level counting cannot separate the two ad sets.

> **WORKING RULE until ad-level UTMs are added: use Meta for RANKING, Shopify for
> LEVEL.** Meta's relative ordering of cold ad sets is still useful; its absolute
> ROAS is ~two-thirds of reality, and it flatters catalog and retargeting.

### Also flagged (optimization, not attribution)

`PageView` and `ViewContent` carry two CAPI diagnostics: the server sends IPv4
while the pixel sends IPv6, and **70-73% of server events send client IPs that
do not match the pixel's**, which Meta warns hurts attribution and optimization.
Not flagged on Purchase, so it affects optimization signal rather than the
purchase gap - worth fixing but second priority behind the UTMs.

## Dec 1 - THE BIG SCALE TEST: S3 - Copy to `$300`, S3 to `$200`

George raised **S3 - Copy `$150` -> `$300`** and **S3 `$150` -> `$200`**. The pair
goes from `$300`/day to **`$500`/day (+`$200`, +67%)**. He asked for close
tracking: *"This is a meaningful bump and i want to make sure we track it."*

This differs from the recommended design (`$250`/`$50`, net-zero). Logged as
executed, not as advised.

### BASELINE - the numbers this test is measured against

Four closed days at `$150`/`$150` (Nov 27-30):

| | Spend | Purch | Revenue | ROAS | CPA |
| --- | --- | --- | --- | --- | --- |
| S3 - Copy | `$629.65` | 31 | `$1,218.84` | **1.94** | `$20.31` |
| S3 | `$585.38` | 29 | `$1,142.84` | **1.95** | `$20.19` |
| **PAIR** | **`$1,215.03`** | **60** | **`$2,361.68`** | **1.94** | **`$20.25`** |

**Per day: `$303.76` spend · 15.0 purchases · `$590.42` revenue.**

Daily detail (note the volatility - this is why 3 days is the minimum):

| Date | S3 - Copy | S3 |
| --- | --- | --- |
| Nov 27 | `$162.60`, 4 purch, **0.88** | `$155.09`, 10 purch, **2.88** |
| Nov 28 | `$153.25`, 6 purch, 1.43 | `$151.26`, 6 purch, 1.63 |
| Nov 29 | `$155.25`, **15 purch, 4.08** | `$132.31`, 5 purch, **1.32** |
| Nov 30 | `$158.55`, 6 purch, 1.41 | `$146.72`, 8 purch, 1.87 |

### MEASURE THE PAIR, NOT EACH AD SET

They are statistically one unit (1.94 vs 1.95 on four days) chasing the same
audience with auction dedupe between them. **Splitting credit between them is
meaningless.** Every figure below is for the pair combined.

### PRE-REGISTERED BAR

AOV on these orders is ~`$40`; margin per order ~`$20`.

**The number to check: purchases per day from the pair.**

| Pair purchases/day at ~`$500` spend | Verdict |
| --- | --- |
| **24+** | holds 1.94 - the money is working, keep and go further |
| 22-23 | breakeven only - revert to `$150`/`$150` |
| **Under 22** | losing on the increment - revert |

Equivalently, on the increment itself (`+$196`/day of spend):

| Incremental CPA over 3 days | Verdict |
| --- | --- |
| **Under `$22`** | working |
| `$22-28` | neutral - revert |
| **Over `$28`** | ceiling found - revert, location now known |

**Three closed days minimum.** S3 - Copy alone ran 0.88 -> 4.08 on consecutive
days; a one-day read is worthless in either direction.

### THE FIRST SIGNAL IS CHEAPER THAN ROAS: do they even spend it?

At `$150` both consistently spent `$150-163` (105% of budget). **If S3 - Copy
cannot reach `$300`, the test answers itself for free.** Day-1 pacing is the
first thing to read - before any ROAS judgment.

### TWO THINGS THIS DESIGN CHANGES

**1. It no longer measures S3 - Copy's ceiling.** Raising both means S3 at `$200`
competes harder for the same audience while S3 - Copy tries to reach `$300`. The
question being answered is now **"can the pair absorb `$500`?"** - still useful,
but not the S3 - Copy ceiling question.

**2. Account exposure.** Nominal committed budget is now roughly **`$850-1,025`**
(pair `$500` + cost cap `$100` + Scaling `$100` + Catalog `$50` + Grid 2 `$25` +
Retargeting `$25` + Just Released `$25` + Ad Sets 26/27 `$25` + mostly-dead bid
caps ~`$175`). Realistic actual spend ~`$700-800`.

**Context from the week: every spend level above ~`$760` has produced declining
returns.** Nov 27 `$629` -> **3.49**; Nov 28 `$760` -> 2.30; Nov 30 `$769` ->
2.37. The risk here is the account total, not the pair in isolation.

**Supporting evidence that the 1.94 is real:** the Testing Campaign (which holds
both ad sets) has the smallest Meta-vs-Shopify attribution gap of any big
spender - **82%** of its Meta orders also show in last-click UTM data, against
20% for the catalog and 33% for Bid Cap 11/19. So this is not an
under-reporting artifact; 1.94 is close to the true figure.

### Dec 1, 9pm - scale test DAY 1 (partial day; budgets changed 11:40am)

| | Budget | Spent | Left | Purch | Revenue | ROAS |
| --- | --- | --- | --- | --- | --- | --- |
| **S3 - Copy** | `$300` | **`$272.14`** | `$27.86` (91%) | 11 | `$417.10` | 1.53 |
| **S3** | `$200` | **`$214.89`** | **`$0` (107%)** | 8 | `$282.88` | 1.32 |
| **PAIR** | **`$500`** | **`$487.03`** | - | **19** | **`$699.98`** | **1.44** |

**PACING: PASSED.** S3 at 107% of `$200`, S3 - Copy at 91% of `$300` with three
hours left. **Delivery is not the constraint - the pair can absorb `$500`.** That
question is settled and it did not cost anything to answer.

**EFFICIENCY: failing so far.** Against the baseline (`$303.76` -> 15.0
purchases/day):

- Incremental spend **+`$183.27`** -> incremental purchases **+4**
- **Incremental CPA `$45.82`** against a `$28` revert line

To reach the pass bar the pair needs **24 purchases**; at 9pm it has 19 with ~3
hours left. 21 purchases would be a `$32.67` incremental CPA (still over), 24
would be `$21.78` (pass).

**NO ACTION TAKEN.** The pre-registered rule is three CLOSED days, and today is a
partial day at the new budgets. S3 - Copy alone has run 0.88 -> 4.08 on
consecutive days; four previous early calls in this log were wrong. Dec 2 is day
1 proper.

### Dec 1 account total - the bigger concern

**~`$857` spent by 9pm, projecting `$880-900`** against the ~`$850` committed.
Shopify: **47 orders, `$1,888.18`** - a good day in absolute terms, better than
Nov 30's 42 orders.

**Real ROAS `$1,888.18` / `$857.45` = 2.20 · CPA `$18.24`.**

| Date | Spend | Real ROAS |
| --- | --- | --- |
| Nov 27 | `$629` | **3.49** |
| Nov 29 | `$784` | 2.75 |
| Nov 30 | `$769` | 2.37 |
| **Dec 1** | **~`$880`** | **2.20** |

**Monotonic decline across the top of the range, and Dec 1 is the lowest ROAS of
the holiday week on the highest spend ever.** Still above the 2.06 90-day
average, so the day is profitable - but this is the pattern the spend-ceiling
finding predicted.

### Dec 1 standouts

| Ad set | Spent | Purch | ROAS | Capped? |
| --- | --- | --- | --- | --- |
| **Scaling Campaign** | `$92.61` | 6 | **2.82** | **yes (`$0` of `$100`)**, 20 ATC |
| Retargeting | `$22.80` | 1 | **2.84** | nearly (`$2.20` left) |
| $18 cost cap rung | `$41.65` | 3 | **2.42** | CBO |
| $20 cost cap rung | `$82.46` | 4 | 1.91 | CBO |
| Catalog | `$52.57` | 3 | 1.88 | CBO |

**Scaling Campaign is the one thing both capped and performing** - 2.82 on
`$92.61` with 20 add-to-carts, fully out of budget. The best candidate for new
money, ahead of the S3 pair.

**Zero purchases today:** Grid 2 (`$26.62`, capped) · **Just Released (`$22.52`,
CPC `$1.61`, CTR 1.23%** - a bad day after 2.96 on seven days; watch, do not
cut) · Ad Set 26 (`$8.35`) · Ad Set 27 (`$11.38`) · `$28` bid cap (`$6.55`).

## Dec 1 CLOSED - record spend, worst ROAS of the week - and the test verdict

**`$983.21` spend (a record by `$200`) · 47 orders · `$1,888.18` · real ROAS
1.92 · CPA `$20.92`.** Meta: 39 purchases / `$1,516.72` (1.54), capturing **83%**.

| Date | Spend | Orders | Revenue | **Real ROAS** | CPA |
| --- | --- | --- | --- | --- | --- |
| Nov 27 | `$629` | 50 | `$2,194` | **3.49** | `$12.57` |
| Nov 28 | `$760` | 39 | `$1,750` | 2.30 | `$19.49` |
| Nov 29 | `$784` | 53 | `$2,151` | 2.75 | `$14.78` |
| Nov 30 | `$769` | 42 | `$1,824` | 2.37 | `$18.30` |
| **Dec 1** | **`$983`** | 47 | `$1,888` | **1.92** | **`$20.92`** |

**First day this week below the 2.06 90-day average.** Against Nov 30:
**+`$214` of spend bought +`$65` of revenue - a 0.30 marginal ROAS.**

### SCALE TEST VERDICT: failed the pre-registered bar on day 1

| | Budget | Spent | % | Purch | Revenue | ROAS |
| --- | --- | --- | --- | --- | --- | --- |
| S3 - Copy | `$300` | `$322.50` | 108% | 14 | `$551.67` | 1.71 |
| S3 | `$200` | **`$241.33`** | **121%** | 8 | `$282.88` | 1.17 |
| **PAIR** | `$500` | **`$563.83`** | **113%** | **22** | `$834.55` | **1.48** |

Against baseline (`$303.76` -> 15.0 purchases/day):

> **Incremental +`$260.07` -> +7 purchases = `$37.15` CPA** (revert line was `$28`)
> **22 purchases against the 24 needed**

**Fails both measures.**

**They spent `$563.83` on a `$500` budget - S3 ran 121%.** Meta's daily flex runs
to ~25%, so **a budget here is set 13% below what it actually spends.** Set
`$350` and expect ~`$395`.

**What the test settled:** the pair CAN absorb `$500` - delivery was never the
limit, they took 113% of it. **What they cannot do is convert it.** This is the
**seventh** doubling to fail on this account, and the cleanest, because it was
measured against a recorded baseline with the bar set in advance.

### George's changes, Dec 2 10:35-10:39am (from the activity log)

| Time | Change | |
| --- | --- | --- |
| 10:35 | **S3 - Copy `$300` -> `$200`** | -`$100` |
| 10:36 | **S3 `$200` -> `$150`** | -`$50` |
| 10:36 | Ad `Final_Black` (Ad Set 27) -> Inactive | - |
| 10:39 | **Grid 2 `$25` -> `$12.50`** | -`$12.50` |

**Total -`$162.50`/day. Pair `$500` -> `$350`.**

### Assessment

**The revert was right.** He acted on one closed day where three were
pre-registered, and that is defensible **because two independent measures agreed**:
the ad-set incremental CPA failed (`$37.15` vs `$28`) AND the account-level ROAS
failed on its own (1.92, worst of the week). The three-day rule guards against
noise in a single measure; when two agree, waiting buys less.

> **REFINEMENT TO THE 3-DAY RULE: one closed day is enough to act when a second,
> independent measure fails in the same direction.** Ad-set increment plus
> account-level ROAS are independent enough to count.

**He did not snap back to `$150`/`$150` - he went to `$200`/`$150`.** Better than
a full revert: **`$200` on S3 - Copy is an untested middle** between the proven
`$150` and the failed `$300`, so information is preserved rather than discarded.

**Grid 2 to `$12.50` is clearly right.** Dec 1: `$29.08` spent (over its `$25`),
**zero purchases**, 1 ATC. Four-day total `$102.64` for **one** purchase.

### Left unchanged, and should not have been

**1. Scaling Campaign is the best performer and is capped.** Dec 1: `$102.82`,
6 purchases, **2.54 ROAS, 21 ATC**, `$0` budget remaining on `$100`. Two
consecutive days at 2.82 then 2.54. **Recommend `$100` -> `$125`** - the `$25`
step size that has worked every time, into the only thing both capping and
performing.

**2. Ad Set 26: four consecutive zero days** - `$16.89`, `$16.39`, `$9.36`, all
with **zero purchases AND zero add-to-carts**. Flagged Dec 1, still running.
**Pause.**

**3. Just Released: `$25.06` for zero on Dec 1** after 5.51 / 2.18 / 2.61. One
bad day after three good - watch, do not cut.

### Dec 2 opening - sharply slower

| | Orders | Revenue |
| --- | --- | --- |
| Dec 1 @ 10:48am | **15** | **`$550.58`** |
| **Dec 2 @ 10:42am** | **4** | **`$144.78`** |

**A 73% drop at the same hour.** If it holds, today lands near `$600` of revenue
- which makes the cuts well-timed rather than premature.

Post-change realistic spend lands near **`$786`** (allowing the 13% overspend),
which is the Nov 29 level that returned 2.75.

## DAY-OF-WEEK ANALYSIS - 4 months, Shopify + Meta (Aug 4 - Dec 1, 120 days)

Method: Shopify revenue and orders joined to Meta daily spend. Because spend
tripled over the period (~`$200`/day in August to ~`$400` in late November), the
primary table indexes **each day against its own week's average**, which removes
the time trend entirely. Black Friday week (Nov 26 - Dec 1) excluded as a
6-day anomaly. 16 full weeks.

### RANKING, best to worst (1.00 = that day equals its own week)

| Rank | Day | **ROAS index** | median | Orders index | **Spend index** |
| --- | --- | --- | --- | --- | --- |
| **1** | **Monday** | **1.236** | **1.296** | 0.983 | **0.883** |
| 2 | **Saturday** | **1.106** | 1.065 | 1.022 | 0.991 |
| 3 | Thursday | 1.047 | 0.946 | 1.057 | 1.007 |
| 4 | Friday | 0.978 | 0.948 | 1.024 | 1.016 |
| 5 | **Sunday** | 0.942 | **0.854** | 1.183 | **1.255** |
| 6 | Wednesday | 0.926 | 0.957 | 0.901 | 0.930 |
| 7 | **Tuesday** | **0.888** | 0.938 | **0.830** | 0.911 |

### Raw 4-month figures (ex-BF week)

| Day | Real ROAS | CPA | Rev/day | Orders/day | Spend/day | AOV |
| --- | --- | --- | --- | --- | --- | --- |
| **Monday** | **2.56** | **`$18.32`** | `$579` | 12.4 | `$227` | **`$46.82`** |
| Saturday | 2.32 | `$19.78` | `$538` | 11.8 | `$232` | `$45.80` |
| Thursday | 2.14 | `$20.10` | `$496` | 11.6 | `$232` | `$42.93` |
| Tuesday | 2.09 | `$20.44` | `$470` | 11.0 | `$225` | `$42.70` |
| Wednesday | 2.05 | `$20.57` | `$490` | 11.6 | `$240` | `$42.10` |
| Friday | 2.04 | `$20.62` | `$475` | 11.3 | `$233` | `$41.99` |
| **Sunday** | **1.92** | **`$22.90`** | `$528` | 12.0 | **`$275`** | `$44.01` |

Account average across the 120 days: **2.15 real ROAS, `$20.38` CPA.**

### THE TWO FINDINGS THAT MATTER

**1. Monday is the best day AND the most underfunded.** ROAS index 1.236
(median 1.296), `$18.32` CPA, and the **highest AOV of the week at `$46.82`** -
~11% above Friday or Wednesday, so baskets are genuinely bigger. **Yet its spend
index is 0.883: 12% LESS money than an average day.**

**2. Sunday is the mirror image: over-funded, not bad.** Spend index **1.255**
(25% above average, the highest of any day) for the **worst median ROAS of the
week (0.854)**. Its ORDERS index is 1.183 - demand is real, it just does not
scale to justify 25% more spend.

Confirmed directly: **Sundays below median spend returned 2.42 ROAS; Sundays
above median returned 1.77.**

### George's Wednesday hunch: close, but Tuesday is worse

Wednesday is **6th (0.926)** - bottom half, as he suspected, but **Tuesday is
last (0.888)** with the week's lowest demand at a **0.830 orders index, 17%
below the weekly order rate.**

Tuesday / Wednesday / Sunday sit at 0.888 / 0.926 / 0.942 - **inside the noise
band for n=16, so treat them as a tied bottom group.** Only Monday and Saturday
separate clearly from the pack.

### A correction to the spend-ceiling narrative

Pooling all 120 ex-BF days by spend bucket:

| Daily spend | ROAS | Days |
| --- | --- | --- |
| under `$150` | 1.96 | 15 |
| `$150-250` | 2.20 | 52 |
| `$250-350` | 2.12 | 37 |
| `$350+` | 2.15 | 10 |

**ROAS is flat from `$150` to `$450`/day.** The degradation documented during
Black Friday week appeared only above ~`$760`/day - well above any of these
buckets. So **the account handles `$150-450`/day with no efficiency penalty**;
the ceiling is real but sits much higher than the normal operating range.

### ACTIONS

> **Monday morning: +15%. Sunday morning: -20%.** On a `$400` base that is
> Monday ~`$460`, Sunday ~`$320`. Both inside the 20-25% band that does not
> reset learning, both in the direction 16 weeks of data points.

Day-of-week budgets are not settable on daily-budget ad sets without switching
to lifetime budgets and dayparting - not worth the complication given George
edits the account each morning anyway.

> **STOP READING TUESDAY AND WEDNESDAY AS SIGNALS.** They are structurally
> 8-11% below the week. Four of the five cut recommendations in this log that
> George declined and was right about were made on weak days.

**Dec 2 context:** today is a **Tuesday** - the statistically worst day, 17%
below the normal order rate. George's read that it is "just a bad day" is
correct, and it is not even random.

## BREAKEVEN ECONOMICS - solved (Dec 2)

Printify Premium pricing supplied by George, plus a **`$0.59` neck label on every
shirt**. Verified against his billing screenshots: a single XL order showed
`$8.85` production (= `$8.26` + `$0.59`) and a 2x 3XL order showed `$22.08`
(= 2 x `$11.04`). Both match exactly.

| Size | Premium price | + label | **Cost** |
| --- | --- | --- | --- |
| S/M/L/XL | `$8.26` | `$0.59` | **`$8.85`** |
| 2XL | `$9.45` | `$0.59` | **`$10.04`** |
| 3XL | `$10.45` | `$0.59` | **`$11.04`** |

**Blended unit cost `$9.12`** at his size mix (80.8% / 15.2% / 4.0%).

**Printify shipping decodes as: `$4.95` first item + `$2.40` each additional +
`$0.40` flat surcharge.** At 1.308 units/order = **`$6.09`**.

### THE ANSWER

Per order, 30 days to Dec 2 (665 orders, 870 units, `$28,276.55`):

| | |
| --- | --- |
| Revenue (ROAS numerator) | **`$42.52`** |
| - sales tax remitted | -`$0.14` |
| **= kept** | **`$42.38`** |
| - Printify production (1.308 x `$9.12`) | -`$11.93` |
| - Printify shipping | -`$6.09` |
| - payment processing (2.9% + `$0.30`) | -`$1.53` |
| - Printify sales tax (~half of orders) | -`$0.55` |
| **= CONTRIBUTION** | **`$22.28`** |

> **BREAKEVEN CPA `$22.28` · BREAKEVEN ROAS 1.90**
> (1.86 with no Printify tax, 1.96 if every order is taxed)

The 1.75 figure used all week was slightly generous but close enough that no
call made on it was wrong.

### Profitability

**30 days: `$12,702.98` spend · 665 orders · `$28,276.55` · 2.23 ROAS ·
`$19.10` CPA.** Contribution after ads **`$3.18`/order = ~`$2,113`/month**
before fixed costs - a **7.5% net margin**.

Holiday week re-read against the real line:

| Day | CPA | Per order | Day total |
| --- | --- | --- | --- |
| Nov 27 | `$12.58` | **+`$9.70`** | **+`$485`** |
| Nov 29 | `$14.82` | +`$7.46` | +`$395` |
| Nov 30 | `$18.32` | +`$3.96` | +`$166` |
| Nov 28 | `$19.52` | +`$2.76` | +`$108` |
| **Dec 1** | `$20.93` | +`$1.35` | **+`$64`** |

**Dec 1 was NOT a loss - it was a thin profit.** `$983` of spend earned `$64`.

### NEW DECISION RULE (replaces all earlier breakeven estimates)

| CPA | Verdict |
| --- | --- |
| under `$18` | strong - push |
| `$18-22` | acceptable |
| **over `$22.28`** | **losing money** |

### TWO LEVERS LARGER THAN ANY AD OPTIMISATION FOUND THIS WEEK

**1. Shipping loses `$1.64` per order.** He collects **`$4.45`** and pays
Printify **`$6.09`** - **-`$1,091`/month**. Raising the shipping charge `$2`
would add **`$1,330`/month, a 63% increase in total profit**, from one Shopify
field. Will cost some conversion, so test - but no ad-side change discussed this
week moves `$1,330`/month.

**2. The Printify sales tax may be avoidable.** One order was charged `$1.11`,
another `$0`. **If no resale certificate is on file with Printify**, he is paying
sales tax on goods he resells. At ~`$0.55`/order that is **`$366`/month,
`$4,400`/year.**

Combined: **+`$1,696`/month against a current `$2,113`** - close to doubling
profit without touching an ad.

### Plus sizes are fine - stop worrying about them

3XL sells at `$32.52` against `$11.04` cost = **`$21.48` margin**, vs L at
`$29.02` against `$8.85` = `$20.17`. **3XL is his best-margin size.**

### CORRECTION - breakeven is NOT a constant, and Dec 1 WAS a loss

George's actual P&L for Dec 1: **operating income -`$27.05` (-1.44% margin)**.
The entry above called it a `+$64` thin profit. **Wrong on two counts.**

| | model | George's actual | diff |
| --- | --- | --- | --- |
| Revenue kept | `$1,875.67` | `$1,875.67` | - |
| Printify | `$846.94` | **`$829.34`** | -`$17.60` |
| Payment processing | `$71.91` | `$72.18` | +`$0.27` |
| **Overhead** | **`$0.00`** | **`$18.00`** | **+`$18.00`** |
| **Operating income** | -`$26.38` | **-`$27.05`** | |

Corrected model now reconciles to within **`$0.67`**.

**ERROR 1: `$18`/day overhead omitted** (`$540`/month) - never asked for it.

**ERROR 2, the substantive one: a 30-day AVERAGE contribution per order was
applied to a day whose AOV was below average.** Dec 1 AOV `$40.17` vs the
30-day `$42.52` (-5.5%). **Printify cost is nearly fixed per order (`$17.65`
calibrated from his actual), so AOV moves contribution almost 1:1.**

> **BREAKEVEN IS A FUNCTION OF THAT DAY'S AOV, NOT A FIXED NUMBER.**
> **Rule of thumb: breakeven CPA = AOV - `$19.50`.**

| AOV | BE CPA | **BE ROAS** |
| --- | --- | --- |
| `$36` | `$16.49` | **2.18** |
| `$38` | `$18.43` | 2.06 |
| **`$40`** | **`$20.36`** | **1.96** |
| `$42` | `$22.30` | 1.88 |
| `$44` | `$24.23` | 1.82 |
| `$46` | `$26.17` | 1.76 |

A `$6` AOV swing moves breakeven ROAS by **0.42** - a wider range than any
ad-side lever discussed this week.

### The week, recalculated with overhead and per-day AOV

| Day | Spend | Ord | AOV | CPA | BE CPA | **Operating income** |
| --- | --- | --- | --- | --- | --- | --- |
| Nov 26 | `$517` | 23 | `$39.94` | `$22.47` | `$19.92` | **-`$58.60`** |
| Nov 27 | `$629` | 50 | `$43.88` | `$12.58` | `$24.16` | **+`$578.84`** |
| Nov 28 | `$761` | 39 | `$44.88` | `$19.52` | `$25.02` | +`$214.40` |
| Nov 29 | `$785` | 53 | `$40.59` | `$14.82` | `$20.99` | +`$327.39` |
| Nov 30 | `$769` | 42 | `$43.42` | `$18.32` | `$23.64` | +`$223.73` |
| **Dec 1** | `$984` | 47 | `$40.17` | `$20.93` | `$20.55` | **-`$17.83`** |
| | | | | | | **+`$1,268`** |

**Nov 26 was also a loss (-`$58.60`)** - previously logged as weak, never as
negative.

### STRATEGIC CONSEQUENCE: AOV is the strongest lever available

Every `$1` of AOV = `$1` of contribution per order = **`$665`/month** at current
volume. Moving `$40` -> `$44` widens breakeven CPA by ~`$4` and turns every
marginal day this week profitable.

**THE SPECIFIC MISALIGNMENT: the free-shipping threshold is `$70` and AOV is
`$42`.** One shirt is `$29-32`; two shirts is `$58-64`. **The threshold sits
just ABOVE where a two-shirt order lands, so it pulls nobody up.** It is set in
the one place that cannot work.

**Recommendation: test `$55-58`.** Each extra unit is worth ~**`$17.75`** of
contribution (`~$29` revenue - `$8.85` production - `$2.40` incremental
shipping). Converting 10% of orders from one shirt to two is ~`$1,170`/month
gross, less forgone shipping revenue on orders now crossing free - call it
**`$800-900` net**; at 20% it roughly doubles current profit.

Ranked by size, the three non-ad levers now on the table:
1. **Free-shipping threshold `$70` -> `$55-58`** (~`$800-900`/month, possibly 2x)
2. **Shipping charge +`$2`** (~`$1,330`/month, costs some conversion)
3. **Printify resale certificate** (~`$366`/month, pure recovery)

## THE 48% RULE - derived from George's actual daily P&L (Nov 17 - Dec 1)

George supplied his real daily P&L. **His Facebook spend column matches the Meta
API figures to within ~$1/day across all 15 days**, so the join is clean and
every earlier spend figure in this log is validated.

**15 days: `$8,425.16` of ad spend -> `$1,522.29` operating income.**
**= `$101.49`/day, and `$0.181` of profit per `$1` of ads. Four losing days.**

### THE MATCHED-WEEKDAY TEST (controls for day-of-week entirely)

| | Spend | Revenue | **Profit** |
| --- | --- | --- | --- |
| **Tue Nov 18** | `$428` | `$1,030` | **+`$81.00`** |
| **Tue Nov 25** | **`$615`** | `$1,205` | **-`$74.50`** |
| **Wed Nov 19** | `$450` | `$1,019` | **+`$92.79`** |
| **Wed Nov 26** | **`$516`** | `$953` | **-`$57.32`** |

Same weekday, one week apart. **Tuesday: `$187` more spend = `$156` worse.
Wednesday: `$66` more spend = `$150` worse.** This is the cleanest causal
evidence in the whole log - it is not a day-of-week artifact.

### Pre-holiday window (Nov 17-26)

| | Days | Avg spend | Avg revenue | **Avg profit** | Margin |
| --- | --- | --- | --- | --- | --- |
| **Under `$470`** | 7 | `$407` | `$1,106` | **+`$106`/day** | **+9.9%** |
| **Over `$470`** | 3 | `$550` | `$1,025` | **-`$68`/day** | **-7.0%** |

**`$142`/day more spend bought `$81`/day LESS revenue.** The three most
profitable days were at `$376`, `$394`, `$401` of spend (+`$121`, +`$168`,
+`$202`).

### >>> THE 48% RULE <<<

Checked against all 15 days, no exceptions:

> **Breakeven ad spend = 48% of that day's gross sales, minus `$18`.**
> **If ad spend exceeds ~49% of gross sales, the day loses money.**

| Day | Spend / gross sales | Result |
| --- | --- | --- |
| Nov 27 | 26.6% | +`$450` |
| Nov 23 | 30.9% | +`$202` |
| Nov 21 | 34.9% | +`$168` |
| Nov 20 | 38.1% | +`$121` |
| Nov 24 | 39.3% | +`$69` |
| Nov 30 | 41.1% | +`$155` |
| Nov 28 | 41.4% | +`$111` |
| Nov 18 | 41.5% | +`$81` |
| Nov 19 | 44.2% | +`$93` |
| **Dec 1** | **50.5%** | **-`$27`** |
| Nov 25 | 51.1% | -`$75` |
| Nov 26 | 54.2% | -`$57` |
| Nov 22 | 56.4% | -`$72` |

Derivation: gross profit runs ~52% of gross sales, merchant fees ~3.7%,
overhead `$18`/day. So breakeven spend = 0.483 x revenue - `$18`.

**This beats a fixed dollar ceiling because it SELF-ADJUSTS FOR DEMAND** - which
is exactly why Black Friday was profitable at `$628` (26.6% of a `$2,365` day)
while Nov 22 lost money at `$517` (56.4% of a `$918` day). **The ceiling is a
ratio, not a number.** This supersedes every fixed spend-ceiling estimate
earlier in this log.

### Current position and recommendation

Running `$700-983`/day against revenue settling at `$1,850-1,950`, so the 48%
line is ~`$880` - which is why Dec 1 at `$983` lost money narrowly. **If demand
reverts to the pre-holiday `$1,000-1,200`/day, the ceiling drops to
`$460-560`.**

> **RECOMMENDATION: take the account to `$450-500`/day now and let the 48% rule
> raise it back only when revenue justifies it.**

Scale: `$407`/day averaged **+`$106`/day**; `$550`/day averaged **-`$68`/day**.
A **`$174`/day swing - about `$5,200`/month.**

### All levers, ranked

| Lever | Monthly value |
| --- | --- |
| **Spend discipline (48% rule)** | **~`$5,200`** |
| Shipping charge +`$2` | ~`$1,330` |
| Free-shipping threshold `$70`->`$55` | ~`$800-900` |
| Printify resale certificate | ~`$366` |

## FULL-YEAR P&L ANALYSIS - the 48% rule confirmed, and a day-of-week reversal

George supplied his complete daily P&L (365 columns, 176 trading days). **The
sheet's year label reads 2025 while Shopify/Meta report 2026; values match
exactly day-for-day, so it is a header label only.**

### Mature period (Aug 2 - Dec 1, 121 days with ad spend)

**Revenue `$72,839` · ads `$31,459` (43.2% of revenue) · profit `$2,416` ·
margin 3.32%.** 64 profitable days (+`$6,270`), 57 losing days (-`$3,855`).

Whole history (175 days): `$77,269` revenue, `$33,203` ads, **`$2,179` profit,
2.82% margin, `$0.066` of profit per `$1` of ads.**

### THE 48% RULE - CONFIRMED ACROSS 121 DAYS

| Ads as % of revenue | Days | Avg profit/day | Margin | **Total profit** |
| --- | --- | --- | --- | --- |
| **under 35%** | 34 | **+`$137.30`** | **17.82%** | **+`$4,668`** |
| 35-40% | 13 | +`$50.64` | 7.38% | +`$658` |
| 40-45% | 18 | +`$43.53` | 5.70% | +`$784` |
| **45-50%** | 7 | **+`$7.90`** | **1.35%** | +`$55` |
| 50-55% | 16 | -`$34.94` | -5.92% | -`$559` |
| **55%+** | **33** | **-`$96.69`** | **-30.56%** | **-`$3,191`** |

**Perfectly monotonic. Breakeven sits in the 45-50% band at +`$7.90`/day** -
exactly where the 15-day sample put it. A rule derived from two weeks holds over
four months.

> **34 days under 35% earned `$4,668`. 33 days over 55% lost `$3,191`.**
> **Those 33 days destroyed two-thirds of what the good days made.** Full-year
> profit is `$2,416`; without the 55%+ days it would be `$5,607`.

### AUGUST vs NOVEMBER - the decisive comparison

| Month | Revenue | Ads | **Ads/rev** | Printify | **Profit** | Margin |
| --- | --- | --- | --- | --- | --- | --- |
| **Aug** | `$14,546` | `$5,021` | **34.5%** | 41.4% | **+`$1,794`** | **+12.34%** |
| Sep | `$18,452` | `$7,803` | 42.3% | 42.1% | +`$579` | +3.14% |
| **Oct** | `$9,920` | `$5,663` | **57.1%** | 42.4% | **-`$1,355`** | -13.66% |
| **Nov** | `$27,972` | `$11,988` | 42.9% | 42.5% | +`$1,425` | +5.09% |

> **November did 92% MORE revenue than August and made 21% LESS money.**

**Printify holds at 41.4 / 42.1 / 42.4 / 42.5% every month.** Discounts, fees and
overhead barely move either. **Exactly one variable decides profitability: ads as
a share of revenue.**

That also derives the 48% line arithmetically:
100% - 42.5% Printify - 4.5% discounts - 3.7% fees - 2% overhead = **47.3%
available for ads.**

### DAY OF WEEK - REVERSES THE EARLIER (ROAS-BASED) RANKING

| Day | Profit/day | Margin | **Ads/rev** | Revenue |
| --- | --- | --- | --- | --- |
| **Sunday** | **+`$63.51`** | 9.88% | **38.1%** | `$643` |
| Friday | +`$35.67` | 5.56% | 41.0% | `$642` |
| Thursday | +`$21.36` | 3.52% | 42.1% | `$608` |
| Wednesday | +`$7.22` | 1.31% | 45.0% | `$551` |
| Saturday | +`$5.46` | 0.86% | 45.4% | `$635` |
| Tuesday | +`$2.94` | 0.54% | 46.4% | `$545` |
| **Monday** | **+`$1.93`** | 0.33% | **45.6%** | `$584` |

**The earlier entry ranked Monday best and Sunday fifth, on ROAS. On PROFIT,
Monday is WORST and Sunday is BEST.** The profit ranking is almost exactly the
ads/rev ranking inverted: Sunday profits because only 38.1% of its revenue goes
to ads; Monday loses because 45.6% does.

> **WITHDRAWN: the "Monday +15% / Sunday -20%" recommendation was precisely
> backwards.** ROAS ignores the cost structure; profit does not. **Rank days by
> profit, never by ROAS.**

### THE OPERATIONAL RULE (supersedes all earlier spend guidance)

> **Set ad spend at 35-40% of trailing 3-day revenue.**

At ~`$1,900`/day revenue that is **`$665-760`/day**; at `$1,200`/day it is
**`$420-480`/day**. It self-adjusts with demand, which a dollar ceiling cannot.

**Prize: moving 43% -> 35% is a 5% vs 18% margin - on `$28k`/month, roughly
`$1,400` vs `$5,000`.**

---

## 2026-12-02 — FATIGUE DECOMPOSED, CONCENTRATION RISK, EMAIL ECONOMICS

George's own account of the arc: August breakout from ~`$20`/day ads with an
unseen bestseller; explosion when cost caps/bid caps went from `$50` to `$200`;
slow fatigue because he stopped adding designs; now plugging two gaps — designs
and email. **All three parts check out against the data.**

### Fatigue is real, and ~60% of it is fixable

| Month | Spend | **CTR** | **CPC** | CPM | Freq |
| --- | --- | --- | --- | --- | --- |
| **August** | `$5,074` | **3.57%** | **`$0.22`** | `$7.90` | 2.24 |
| September | `$7,849` | 2.48% | `$0.43` | `$10.68` | 2.25 |
| October | `$5,674` | 2.30% | `$0.50` | `$11.45` | 2.16 |
| November | `$12,011` | 2.18% | `$0.51` | `$11.08` | 2.04 |
| Dec 1 | `$984` | **1.84%** | **`$0.63`** | `$11.64` | 1.23 |

CTR **-49%**, CPC **+186%**, CPM **+47%** — monotonic every month.

Since `CPC = CPM / (CTR x 10)`:
- **CPM +47% = auction inflation, NOT fixable**
- **CTR -39% = creative fatigue, FULLY fixable**

> **~60% of the cost increase is self-inflicted creative fatigue, ~40% is market.**

**Value of fixing it:** restoring 3.57% CTR at today's `$11.08` CPM gives a
**`$0.31` CPC (-39%)**. November's ads would have been **`$7,313` not `$11,988`**
-> profit **~`$6,100` instead of `$1,425`**; ads/rev **26.2%** instead of 42.9%.

### Concentration risk (90-day product mix)

| Product | Units | Revenue | Share |
| --- | --- | --- | --- |
| **Murder Capital** | **885** | **`$25,841`** | **63.6%** |
| **Little Grey Cells** | 184 | `$5,351` | 13.2% |
| One-Star Review | 67 | `$1,957` | 4.8% |
| Charming Village | 42 | `$1,214` | 3.0% |
| Cabot Cove | 42 | `$1,208` | 3.0% |
| Rolling Ladder Bookshelf | 38 | `$1,117` | 2.8% |

> **Two designs = 77% of the business. One = 64%.**

**`S6 - Little Grey Cells` has sat at `$0` spend while the design does 13% of
revenue as a passenger on Murder Capital's ads.** Cheapest available test —
demand already measured. RECOMMENDED, NOT YET ACTIONED.

### Email is worth 7x an ad order

| | Revenue | Contribution | Ad cost | **Profit** |
| --- | --- | --- | --- | --- |
| Ad-driven order | `$42.52` | `$22.28` | `$19.10` | **`$3.18`** |
| **Email order** | `$42.52` | `$22.28` | **`$0`** | **`$22.28`** |

> **One email order = seven ad orders in profit.**

`$1,000`/month needs either **45 email orders** or **315 ad orders**.
**64 email orders/month doubles November's entire profit** (<10% of volume).
At 20% of orders (~133/mo) = **~`$2,963`/month**.

**Conclusion given to George: the ad account is not the machine, it's the fuel
pump.** Four months of daily optimisation moved margin 3.1% -> 5.1%. Each of
his two new bets is worth more than all of that combined.

---

## 2026-12-02 21:00 CT — S3 PAIR TEST: VERDICT, AND A CHECKOUT PROBLEM

### Part 1 — the scale test is settled, George's revert was correct

**Dec 1 CLOSED (pair, at `$300`/`$200`):**

| Ad set | Spend | Purch | Value | ROAS |
| --- | --- | --- | --- | --- |
| S3 - Copy | `$322.74` | 14 | `$551.67` | 1.71 |
| S3 | `$241.55` | 8 | `$282.88` | 1.17 |
| **PAIR** | **`$564.29`** | **22** | **`$834.55`** | **1.48** |

Baseline (4 closed days at `$150`/`$150`): `$303.76`/day, 15.0 purch, 1.94 ROAS.

- Pre-registered bar: **24+ = keep, 22-23 = breakeven/revert, <22 = revert**
  -> **22 purchases = revert band.**
- **Incremental CPA = (`$564.29` - `$303.76`) / (22 - 15) = `$37.22`**
  vs a `$28` revert line. **FAILED on both measures.**

**George reverted Dec 2 morning (Power Editor):**

| Time | Object | From | To |
| --- | --- | --- | --- |
| 10:35 AM | S3 - Copy | `$300` | `$200` |
| 10:36 AM | S3 | `$200` | `$150` |
| 10:39 AM | Grid 2 - Murder Capital | `$25` | `$12.50` |

**Freed: `$162.50`/day.** (Also Dec 1 10:54 AM: COST CAP campaign `$150` -> `$100`.)

> **This makes SEVEN consecutive failed budget-doubling attempts. The pattern is
> now established beyond doubt: this account does not scale by raising budgets on
> winners. Delivery was never the constraint — the pair spent 113% of budget on
> day 1. Efficiency was.**

**The pre-registered bar worked.** Setting the revert line BEFORE the test
removed the judgement call. Keep doing this.

### Part 2 — Dec 2 is not an ad problem. The checkout broke.

**Account level:**

| Date | Spend | Purch | Value | ROAS | CTR | CPC | CPM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Nov 29 | `$785.33` | 45 | `$1,852.46` | 2.36 | 1.85% | `$0.74` | `$13.66` |
| Nov 30 | `$769.27` | 28 | `$1,080.86` | 1.41 | 1.80% | `$0.83` | `$14.87` |
| Dec 1 | `$983.97` | 39 | `$1,516.72` | 1.54 | 1.84% | `$0.63` | `$11.64` |
| Dec 2 (9pm) | `$630.08` | 15 | `$571.95` | **0.91** | **1.86%** | **`$0.60`** | **`$11.26`** |

**Dec 2 has the BEST CTR, the BEST CPC and the BEST CPM of the four days.** The
ads are working better than they have all week. Traffic volume is normal
(771 sessions vs 787 on Nov 25).

**The Shopify funnel, by day:**

| Date | Sessions | **CR** | ATC | Reached checkout | Completed | **Completed/Reached** |
| --- | --- | --- | --- | --- | --- | --- |
| Nov 25 (Wed) | 787 | 3.05% | 54 | 38 | 24 | 63.2% |
| Nov 27 (BF) | 741 | 6.61% | 88 | 78 | 49 | 62.8% |
| Nov 29 | 874 | 5.95% | 80 | 69 | 52 | 75.4% |
| Nov 30 | 763 | 5.11% | 62 | 57 | 39 | 68.4% |
| Dec 1 | 1,060 | 4.15% | 79 | 59 | 44 | 74.6% |
| **Dec 2** | **771** | **2.20%** | 53 | 41 | **17** | **41.5%** |

- **ATC rate is NORMAL**: 6.87% vs 6.86% on Nov 25. Not broken.
- **Reached-checkout/ATC is NORMAL**: 77.4%, better than Nov 25's 70.4%.
- **Completed/reached-checkout COLLAPSED: 74.6% -> 41.5%.**

> **Customers are arriving at a normal rate, adding to cart at a normal rate,
> reaching checkout at a normal rate, and then not paying. Conversion rate
> 4.15% -> 2.20% in one day, and 2.20% is BELOW the pre-Black-Friday baseline
> (3.05%, 3.25%).**

**Both devices affected, so not a single-browser break:**

| Device | Dec 1 CR | Dec 2 CR | Dec 1 compl. | Dec 2 compl. |
| --- | --- | --- | --- | --- |
| Mobile | 4.04% | **1.69%** | 36/45 = 80% | 11/21 = **52%** |
| Desktop | 6.67% | **6.06%** | 8/13 = 62% | 6/19 = **32%** |

**RULED OUT:**
- Payment gateway failure — Shopify Payments processed all 19 cleanly
- Missing/broken shipping rates — `$4.87`/order, highest of the window
- Device-specific technical break — both mobile and desktop hit

**NOT RULED OUT (George must check):**
1. **Card declines** — these never appear as transactions, so analytics can't see them
2. **A theme or app change deployed Dec 1-2**
3. **`CYBER30` failing at checkout** — see below
4. A top variant unpublished or unavailable

### The CYBER30 anomaly

| Code | Window | Depth | **Uses** |
| --- | --- | --- | --- |
| `BLACKFRIDAY` | Nov 27 - Nov 30 06:00Z | ~29% | **14** |
| `CYBER30` | Nov 30 06:00Z - **Dec 3 06:00Z** | 30% | **1** |

**Same discount depth. BLACKFRIDAY got 14 uses in 3 days; CYBER30 got 1 in 3
days.** Either nobody has been told it exists, or it fails when applied.

> **CYBER30 expires ~midnight tonight (Dec 3 06:00Z) having been used once.**

`CHAPTER20` (evergreen 20%, 270 lifetime uses) is steady throughout — 4-7
orders/day including Dec 2 — so codes in general still work.

### Basket is also shrinking

| Date | AOV | Items/order |
| --- | --- | --- |
| Nov 27 | `$39.27` | 1.40 |
| Dec 1 | `$35.25` | 1.21 |
| Dec 2 | **`$32.18`** | **1.11** |

### THE SPEND DECISION FOR DEC 3

Dec 2's ads/revenue is heading for **~75-85%** — far worse than the -30.6%
margin band. But **cutting spend does not fix a checkout problem.** Order:
fix the checkout, and hold spend down only while it's broken.

| If, by Dec 3 morning... | Then set spend to |
| --- | --- |
| Checkout fixed, CR back to ~4% | **hold ~`$700`/day** (35-40% of trailing revenue) |
| Still converting at ~2.2% | **cut to ~`$350`/day** |

At a 2.20% CR, the 40-45% band requires ~`$336`/day. Spending `$700` into a
half-converting checkout costs roughly **-`$330`/day**.

> **CAVEAT: Dec 2 was read at 9pm with ~3 hours left. Checkout completion lags
> within the day, so 41.5% is somewhat understated. But a 33-point gap is far
> too large for a 3-hour lag alone, and the closed day must be re-read before
> the number is treated as final.**

### RULE ADDED

> **When ROAS falls while CTR, CPC and CPM all IMPROVE, the problem is not in the
> ad account. Check the store funnel before touching a single budget.** Four days
> of budget decisions were made on a metric that was being driven by the checkout.
