<div align="center">

# holiday-kr

**Check South Korean public holidays in Rust, with no API key or network calls**

[![CI](https://github.com/TeiNam/holiday-kr/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TeiNam/holiday-kr/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/holiday-kr)](https://crates.io/crates/holiday-kr)
[![docs.rs](https://img.shields.io/docsrs/holiday-kr)](https://docs.rs/holiday-kr)
[![License](https://img.shields.io/crates/l/holiday-kr)](#license)

![Rust](https://img.shields.io/badge/Rust-1.85%2B-000000?logo=rust&logoColor=white)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/teinam)

[Quick Start](#quick-start) · [Examples](#examples) · [API](#api) · [Data updates](#data-updates) · [Changelog](CHANGELOG.md)

**English** · [한국어](README.ko.md) · [日本語](README.ja.md)

</div>

```rust
use holiday_kr::is_holiday;

assert_eq!(is_holiday(2027, 2, 9), Some(true)); // substitute holiday for Lunar New Year
assert_eq!(is_holiday(2027, 2, 10), Some(false)); // ordinary Wednesday
assert_eq!(is_holiday(1999, 1, 1), None); // year not in the data
```

holiday-kr tells you whether a date is a public holiday in South Korea. The official data is compiled into the crate, so schedulers, payroll and booking code can check dates without calling a government API at runtime.

## Why holiday-kr

- **Nothing to set up.** No API key, no network calls at runtime, and no dependencies.
- **The hard ones are included.** Lunar holidays, substitute holidays (대체공휴일), temporary holidays (임시공휴일) and election days are all in the data.
- **Past years stay correct.** Each year has the holidays that applied then: Constitution Day (제헌절) is there up to 2007 and again from 2026, but not in between.
- **Unknown is not "no".** For a year outside the data, `is_holiday` returns `None` instead of a misleading `false`.
- **Official source, checked weekly.** The data comes from the Korea Astronomy and Space Science Institute (KASI).

## Quick Start

Requires Rust 1.85 or later. In a Cargo project:

```sh
cargo add holiday-kr
```

Put this in `src/main.rs` and run `cargo run`:

```rust
use holiday_kr::holidays_in_month;

fn main() {
    for h in holidays_in_month(2027, 2) {
        println!("{}-{:02}-{:02}  {}", h.year(), h.month(), h.day(), h.name);
    }
}
```

It prints the Lunar New Year (설날) holidays, including the substitute day:

```text
2027-02-06  설날
2027-02-07  설날
2027-02-08  설날
2027-02-09  대체공휴일(설날)
```

## Examples

**Get the names of the holidays on a date.** There can be more than one: in 2025, Buddha's Birthday and Children's Day fell on the same day.

```rust
use holiday_kr::holidays_on;

let names: Vec<_> = holidays_on(2025, 5, 5).iter().map(|h| h.name).collect();
assert_eq!(names, ["부처님오신날", "어린이날"]);
```

**List the holidays in a period.** Both ends are included.

```rust
use holiday_kr::holidays_between;

let chuseok = holidays_between(20270914, 20270916);
assert_eq!(chuseok.len(), 3);
```

**Stop when the year is not covered,** rather than treating it as a working day.

```rust
use holiday_kr::is_holiday;

fn is_day_off(year: u16, month: u8, day: u8) -> Result<bool, String> {
    is_holiday(year, month, day).ok_or_else(|| format!("no holiday data for {year}"))
}

assert_eq!(is_day_off(2027, 12, 25), Ok(true));
assert!(is_day_off(1999, 12, 25).is_err());
```

## API

| Item | Returns |
|---|---|
| `is_holiday(year, month, day)` | `Option<bool>`; `None` if the year is not covered |
| `holidays_on(year, month, day)` | Holidays on one date |
| `holidays_in_month(year, month)` | Holidays in a month |
| `holidays_in_year(year)` | Holidays in a year |
| `holidays_between(start, end)` | Holidays between two `YYYYMMDD` integers, both inclusive |
| `is_covered(year)` | Whether the year is in the data |
| `FIRST_YEAR`, `LAST_YEAR` | First and last year in the data (2004 and 2028 in v0.1.0) |

The list functions return `&'static [Holiday]` in date order. Each `Holiday` has `locdate` (`YYYYMMDD`), `name`, `is_holiday` (public-sector day off), and `year()`, `month()`, `day()`.

Full reference: [docs.rs/holiday-kr](https://docs.rs/holiday-kr) (in Korean).

### Good to know

- **Weekends are not holidays by themselves.** Check the weekday separately if you need business days.
- **Workers' Day (근로자의 날, May 1) is in the data only from 2026.** If you calculate payroll for earlier years, handle it yourself.
- **An empty list can mean two things.** The list functions also return an empty slice for years outside the data; use `is_covered` to tell the difference.
- **Dates are not validated.** An impossible date such as February 30 in a covered year returns `Some(false)`.
- **Match on dates, not names.** Names are in Korean and can differ between years (`석가탄신일`, later `부처님오신날`). Only three are normalized: `기독탄신일` → `성탄절`, `노동절` → `근로자의 날`, `신정` → `1월1일`.

## Data updates

Temporary holidays are often announced at short notice. A [weekly job](.gitea/workflows/update-data.yml) fetches the official data and opens a pull request when something changed; merging it publishes a new patch release.

Your build keeps the data it was compiled with. To pick up new holidays, update and rebuild:

```sh
cargo update -p holiday-kr
```

## Contributing

Issues and pull requests are welcome. This GitHub repository is a mirror, so accepted pull requests are applied to the upstream repository instead of being merged here. Run `cargo test --workspace` before submitting. Do not edit `src/data.rs` by hand: it is generated by `cargo run -p gen`, which needs a data.go.kr key in `DATA_GO_KR_SERVICE_KEY`.

## License

Licensed under either of [Apache License 2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT), at your option.

Holiday data: KASI special-day information (한국천문연구원 특일 정보), from the [Korean public data portal](https://www.data.go.kr/data/15012690/openapi.do).
