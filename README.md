# RANDEVU

**Universal Probabilistic Daily Reminder Coordination System for Anything**

[![crates.io](https://img.shields.io/crates/v/randevu)](https://crates.io/crates/randevu)
[![npm](https://img.shields.io/npm/v/randevu)](https://www.npmjs.com/package/randevu)
[![PyPI](https://img.shields.io/pypi/v/randevu)](https://pypi.org/project/randevu/)

RANDEVU (as in *rendezvous*) turns **any name + any date** into a number.
Everyone who computes it gets the same number - offline, with no server, no
account and nobody in charge. When the number is high, *today is that thing's
day*: everyone who cares about it gets the same reminder and can show up at the
same time, without anyone organizing anything.

```text
RDV("XONOTIC", 2027-01-12)      =  8               a 1-in-256 day for Xonotic
RDVT(0, "XONOTIC", 2027-01-12)  =  23:34:21 UTC    the moment to show up
```

Nobody picked that day. It is plain arithmetic, and it comes out the same on
every computer, forever.

- **UNIVERSAL** - the same object gets the same reminders for everyone
- **PROBABILISTIC** - each reminder level is twice as rare as the one below
- **DAILY** - one value per object per day (UTC)
- **INTRADAY** - optional exact times within the day (RDVT, since v2.0)
- **GENERIC** - works for anything that has a name
- **ADJUSTABLE** - you choose (roughly) how often each object reminds you
- **DETERMINISTIC** - computable for any object and any date, past or future
- **PSEUDORANDOM** - reminders are spread randomly and uniformly
- **OFFLINE** - nothing to host, sign up for or connect to
- **PORTABLE** - under 100 lines of code, anywhere BLAKE3 is available
- **FOSS** - public domain (Unlicense), or MIT / Apache-2.0 if you prefer

## RANDEVU in plain words

**The problem.** An old multiplayer game still has plenty of fans, but one tries
on Tuesday and another on Thursday, so each finds an empty lobby and quits. The
people exist. What's missing is a *when*, and that normally takes an organizer,
an announcement and a way to reach everybody.

**The idea.** Let arithmetic pick the day, so that nobody has to.

- Imagine every thing with a name (an *object*) flips a coin each morning until
  it lands tails. The number of heads is its **RDV** for the day: 0 on half of
  all days, 5 or more about once a month, 8 or more about once in eight months.
- Nobody actually flips coins. The "flips" come from a hash function, a fixed
  recipe that scrambles the object's name together with the date. Same name +
  same date = same flips, on any device, anywhere. Nobody decides the numbers
  and nobody can change them.
- You pick a **threshold** for each object you care about: how special a day
  must be before you act. Thresholds nest (an RDV7 day is also an RDV5 day), so
  the monthly regular and the three-times-a-year casual both show up on the big
  days.
- A day is a long time to wait around, so **RDVT** gives everyone the same time
  of day too, plus backup times in a fixed order.

| Threshold                  | 0 | 1 | 2 | 3 | 5  | 7   | 8   | 10    |
|:---------------------------|:-:|:-:|:-:|:-:|:--:|:---:|:---:|:-----:|
| **Days between reminders** | 1 | 2 | 4 | 8 | 32 | 128 | 256 | 1,024 |

So a threshold of 3 is roughly weekly, 5 monthly, 7 three times a year and 10
once in three years. These are averages: the days come at random, like buses
without a timetable.

**A real example.** Every day in 2027 on which `XONOTIC` (a free arena shooter)
reaches RDV 5 or higher, with its main time of day:

| Date            | RDV | RDVT0 (UTC) |
|-----------------|:---:|:-----------:|
| Tue 12 Jan 2027 |  8  |  23:34:21   |
| Tue 27 Apr 2027 |  5  |  22:00:44   |
| Tue 6 Jul 2027  |  5  |  23:53:30   |
| Wed 18 Aug 2027 |  7  |  06:14:23   |
| Wed 20 Oct 2027 |  6  |  05:48:14   |
| Sun 7 Nov 2027  |  5  |  22:55:28   |
| Sat 18 Dec 2027 |  8  |  22:14:43   |

Nobody scheduled these, and anyone can recompute them. A fan with threshold 5
shows up on all seven days, a fan with threshold 7 on three of them, and on
those three they meet.

**Why it helps.** RANDEVU creates no new attention. It gathers what already
exists into the same moment. In the
[paper](https://github.com/TypicalHog/randevu/blob/main/RANDEVU.pdf)'s worked
example, 400 fans who each play a "dead" 8-player game once a month find a full
lobby about once in 57,000 sessions. Synced on the game's RDV5 days, they fill
it every time.

## What is it good for?

- **Reviving "dead" multiplayer games** - fans who each play now and then all
  play on the same evening instead, say on every RDV8 day.
- **Watching, listening and reading together** - everyone presses play at the
  same RDVT and talks about it afterwards. A site or browser extension could
  schedule "premieres" at a video's RDVT times.
- **Appreciation days** - your favorite book, song, artist, place or event gets
  its own recurring days, shared with every other fan.
- **Rediscovering your own stuff** - run your bookmarks, notes or collection
  through RANDEVU and a few resurface each day, even if you are the only user.
  For about `q` items a day out of `N`, use a threshold near `log2(N / q)`.
- **Communities without a secretary** - topic of the day, module of the week,
  the book club's next read: picked by the calendar, maintained by nobody.
- **Machines** - nodes that must pick the same items without talking to each
  other can use `RDV >= k` as the rule.

## Quick start

| Implementation | Package | Install | RDVT precision |
|----------------|---------|---------|----------------|
| **[Rust](https://github.com/TypicalHog/randevu)** (reference) | [crates.io](https://crates.io/crates/randevu) | `cargo add randevu` | nanoseconds |
| [TypeScript](https://github.com/TypicalHog/randevu-ts) | [npm](https://www.npmjs.com/package/randevu) | `npm install randevu` | milliseconds |
| [Python](https://github.com/TypicalHog/randevu-py) | [PyPI](https://pypi.org/project/randevu/) | `pip install randevu` | microseconds |

All three expose the same two functions, `rdv(object, date)` and
`rdvt(rank, object, date)`, and agree on the results (RDVT to within each one's
precision). The Rust version takes `chrono` dates, so
`cargo add randevu chrono`, then:

```rust
use chrono::Utc;
use randevu::{rdv, rdvt};

fn main() {
    let object = "THE_SIMPSONS";
    let date = Utc::now(); // only the UTC date part is used

    let rdv_value = rdv(object, &date); // today's level: 0, 1, 2, ...
    let rdvt_value = rdvt(0, object, &date); // today's main time (rank 0)

    println!("Object {object} has RDV{rdv_value} today with RDVT0 at {rdvt_value:?}");

    let threshold = 5; // "remind me about once a month"
    if rdv_value >= threshold {
        println!("Today is the day - see you at RDVT0!");
    }
}
```

## How it works

The whole system is two pure functions of an object and a date. No state, no
network, no secrets and no outside input, so the entire future is computable
today.

### RDV: the level of the day

```text
RDV = number of leading zero bits in blake3::keyed_hash(key: DATE, data: OBJECT)
```

OBJECT is any string and DATE is a calendar day in UTC. The key is the date as
ASCII `YYYY-MM-DD`, followed by zero bytes (`0x00`) up to BLAKE3's 32-byte key
size. The data is the object's UTF-8 bytes, exactly as given. The result is a
non-negative integer, and because hash bits behave like fair coin flips:

- RDV is *exactly* `k` on `1 / 2^(k+1)` of days: 50% are RDV0, 25% RDV1, 12.5%
  RDV2 and so on.
- RDV is *at least* `k` on `1 / 2^k` of days, so a threshold of `k` (the lowest
  RDV you act on) means one reminder every `2^k` days on average. An RDV4 day is
  also an RDV3, RDV2, RDV1 and RDV0 day.
- Every day is a fresh draw. An object is never "due", and names that differ by
  one character are completely unrelated.

Base 2 is what makes it all fit: each level is exactly twice as rare as the one
below, so thresholds nest and nothing needs tuning. It is also cheap. The Rust
implementation computes over 10 million RDVs per second on one CPU core.

### RDVT: the time of day

An object has an endless series of RDVTs each day, one per RANK: RDVT0 is the
main one, then RDVT1, RDVT2 and so on. Each comes from the same hash with two
changes: the rank is appended to the date in the key (`YYYY-MM-DD_RANK`, e.g.
`2027-01-12_0`), and the bits are read as a time of day instead of being
counted.

1. Start at 00:00 UTC with an increment of 12 hours.
2. For each bit, first to last: if it is 1, add the increment. Then halve the
   increment.
3. Stop once the increment is too small to matter (1 ns in Rust).

A hash starting with `0110` gives 0·12h + 1·6h + 1·3h + 0·1.5h = 09:00 so far,
and the remaining bits fine-tune it. Each bit picks the earlier or later half of
what is left of the day, so the result is uniformly random over the 24 hours and
different for every rank.

If RDVT0 doesn't work for you, take the lowest rank that does. That keeps
everyone on as few times as possible, and people with the same free hours always
land on the same one.

### Worked example

```text
OBJECT = "XONOTIC"    DATE = 2027-01-12

RDV      key  = "2027-01-12"  (+ zero bytes up to 32 bytes)
         hash = 0088cebf8d37ff77...
         bits = 00000000 1000...        8 zeros before the first 1
         RDV  = 8

RDVT0    key  = "2027-01-12_0"  (+ zero bytes up to 32 bytes)
         hash = fb70ccfd2a32c2ea...
         bits = 1     1    1    1      1     0   1        1         ...
         adds = 12h + 6h + 3h + 1.5h + 45m + 0 + 11m15s + 5m37.5s + ...
         time = 23:34:21.211910434 UTC
```

Every correct implementation reproduces these values. More test vectors: the
unit tests in
[`src/lib.rs`](https://github.com/TypicalHog/randevu/blob/main/src/lib.rs) and
Appendix C of the
[paper](https://github.com/TypicalHog/randevu/blob/main/RANDEVU.pdf).

## Object naming convention

An OBJECT is a string that names something: a game, a movie, a person, a song, a
place, a video, a topic or **literally** anything else. Use only `A-Z`, `0-9`
and `_` whenever possible, and no spaces. The convention exists so that two
strangers who think of the same thing type exactly the same string.

| Rule | Example |
|------|---------|
| Uppercase letters and digits only | Xonotic → `XONOTIC` |
| Spaces and dashes become a single `_` | Star Wars → `STAR_WARS` |
| Full names, Roman numerals become Arabic | GTA V → `GRAND_THEFT_AUTO_5` |
| Movies end with their year of release | The Matrix → `THE_MATRIX_1999` |
| Apostrophes and punctuation are dropped | No Man's Sky → `NO_MANS_SKY` |
| Symbols are spelled out | C++ → `C_PLUS_PLUS`, C# → `C_SHARP` |
| Lookalike symbols become letters | A\$AP Rocky → `ASAP_ROCKY` |
| Periods in version numbers become `_` | Minecraft Beta 1.7.3 → `MINECRAFT_BETA_1_7_3` |
| Years and numbers get a prefix | `YEAR_2000`, `NUMBER_69` |
| Dates are written in ISO 8601 | `2023-08-25` |
| Nothing is abbreviated | `FRIDAY`, `SEPTEMBER` |
| Videos: title, then the video ID as it is | `ME_AT_THE_ZOO_jNQXAC9IVRw` |

Other characters appear only in ISO dates and in external identifiers such as
YouTube video IDs, which stay exactly as they are (a double underscore is fine
if an ID starts with one). Use common sense for symbols: `#` is `_SHARP` in C#,
but could be `_HASH` or nothing at all elsewhere.

### Why so strict?

**To make sure everyone gets the same reminders for the same things on the same
days.** The hash depends on every character, so `HALO_2`, `Halo_2` and `HALO_II`
are three unrelated objects whose fans would never meet. Think of an object as a
password: type the same one as everyone else and you get the same reminders as
everyone else.

If a name could be written in more than one way, say which string you use
wherever your community hangs out, e.g. `XONOTIC, RDV6 and up, RDVT0`. And if
you *want* reminders nobody else shares, append something extra to the name
(long and random if it must stay secret).

## Good to know

- **A convention, not magic.** RANDEVU supplies the days, not the people. It
  coordinates only those who use it. On your own, it is still a handy reminder
  tool.
- **RDV says nothing about the object.** It depends only on the spelling of the
  name and the date. It is an excuse to meet, not a rating or a horoscope.
- **Only agreed-upon names mean anything.** Nobody can change an existing name's
  RDV, but anyone can brute-force a *new* name with a high RDV on a chosen day
  (about `2^k` tries for RDV `k`: a blink for RDV20, minutes for RDV30). Never
  grant privileges based on the RDV of names users can make up.
- **Public by design.** Anyone can compute anyone's days, the uninvited
  included.
- **UTC and awkward hours.** RDVT0 is as likely to fall at 4 a.m. as at 8 p.m.
  your time. That is fair to every time zone in the long run, and it is what the
  other ranks are for.
- **The algorithm is final.** v2.0 (May 2024) switched to a single BLAKE3 call
  and added RDVT, so 1.x values are unrelated. No further changes are planned: a
  second algorithm would be a second calendar.

## Learn more

**[RANDEVU: A Calendar Nobody Has to Keep](https://github.com/TypicalHog/randevu/blob/main/RANDEVU.pdf)**
(PDF, 42 pages) is the long version: a byte-exact spec with test vectors, the
math behind the levels (checked against 2 billion real hashes), how much
synchronizing helps and why, abuse and limits, related work and a frank look at
adoption. Its section 2 is a plain-language tour that needs no math.

## Contributing

RANDEVU is finished. What it needs now is people. Issues, ideas and pull
requests are welcome, especially:

- **Ports** to other languages, or alternative implementations for Rust,
  TypeScript and Python. It is two short functions on top of any BLAKE3 library.
- **Tools** that make it comfortable to use: chat bots ("today is RDV6 for X,
  RDVT0 is at 19:24 your time"), calendar feeds, browser extensions, websites.
- **Stories.** If you start using RANDEVU for something, open an issue and tell
  everyone how it went.

## License

Public domain under
[The Unlicense](https://github.com/TypicalHog/randevu/blob/main/LICENSE.md). If
you prefer, use it under the MIT or Apache-2.0 license instead.
