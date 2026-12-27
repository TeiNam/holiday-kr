<div align="center">

# holiday-kr

**API 키도 네트워크도 없이 Rust에서 대한민국 공휴일 확인**

[![CI](https://github.com/TeiNam/holiday-kr/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TeiNam/holiday-kr/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/holiday-kr)](https://crates.io/crates/holiday-kr)
[![docs.rs](https://img.shields.io/docsrs/holiday-kr)](https://docs.rs/holiday-kr)
[![License](https://img.shields.io/crates/l/holiday-kr)](#라이선스)

![Rust](https://img.shields.io/badge/Rust-1.85%2B-000000?logo=rust&logoColor=white)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/teinam)

[Quick Start](#quick-start) · [사용 예](#사용-예) · [API](#api) · [데이터 갱신](#데이터-갱신) · [변경 이력](CHANGELOG.md)

[English](README.md) · **한국어** · [日本語](README.ja.md)

</div>

```rust
use holiday_kr::is_holiday;

assert_eq!(is_holiday(2027, 2, 9), Some(true)); // 설날 대체공휴일
assert_eq!(is_holiday(2027, 2, 10), Some(false)); // 평범한 수요일
assert_eq!(is_holiday(1999, 1, 1), None); // 데이터에 없는 연도
```

holiday-kr 은 어떤 날짜가 대한민국 공휴일인지 알려 준다. 공식 데이터를 크레이트에 내장해 두었으므로 스케줄러, 급여, 예약 코드에서 실행 중에 공공 API 를 부르지 않고 날짜를 확인할 수 있다.

## 무엇이 좋은가

- **준비할 것이 없다.** API 키도, 실행 중 네트워크 호출도, 의존성도 없다.
- **계산하기 까다로운 날도 들어 있다.** 음력 명절, 대체공휴일, 임시공휴일, 선거일이 모두 데이터에 있다.
- **지난 연도도 그때 기준으로 맞다.** 해마다 그해에 적용된 공휴일이 들어 있다. 제헌절은 2007년까지 있다가 빠지고 2026년부터 다시 나온다.
- **모르는 것을 "아니오"라고 하지 않는다.** 데이터에 없는 연도면 `is_holiday` 가 `false` 대신 `None` 을 돌려준다.
- **공식 데이터를 매주 확인한다.** 한국천문연구원 데이터를 쓴다.

## Quick Start

Rust 1.85 이상이 필요하다. Cargo 프로젝트에서 실행한다.

```sh
cargo add holiday-kr
```

아래 코드를 `src/main.rs` 에 넣고 `cargo run` 을 실행한다.

```rust
use holiday_kr::holidays_in_month;

fn main() {
    for h in holidays_in_month(2027, 2) {
        println!("{}-{:02}-{:02}  {}", h.year(), h.month(), h.day(), h.name);
    }
}
```

대체공휴일까지 포함한 설 연휴가 나온다.

```text
2027-02-06  설날
2027-02-07  설날
2027-02-08  설날
2027-02-09  대체공휴일(설날)
```

## 사용 예

**그날이 무슨 공휴일인지 이름을 얻는다.** 하루에 여러 건일 수 있다. 2025년에는 부처님오신날과 어린이날이 같은 날이었다.

```rust
use holiday_kr::holidays_on;

let names: Vec<_> = holidays_on(2025, 5, 5).iter().map(|h| h.name).collect();
assert_eq!(names, ["부처님오신날", "어린이날"]);
```

**기간 안의 공휴일을 뽑는다.** 양 끝 날짜를 포함한다.

```rust
use holiday_kr::holidays_between;

let chuseok = holidays_between(20270914, 20270916);
assert_eq!(chuseok.len(), 3);
```

**데이터에 없는 연도면 멈춘다.** 평일로 잘못 처리하는 일을 막는다.

```rust
use holiday_kr::is_holiday;

fn is_day_off(year: u16, month: u8, day: u8) -> Result<bool, String> {
    is_holiday(year, month, day).ok_or_else(|| format!("{year}년 공휴일 데이터가 없습니다"))
}

assert_eq!(is_day_off(2027, 12, 25), Ok(true));
assert!(is_day_off(1999, 12, 25).is_err());
```

## API

| 항목 | 반환값 |
|---|---|
| `is_holiday(year, month, day)` | `Option<bool>`. 데이터에 없는 연도면 `None` |
| `holidays_on(year, month, day)` | 그 날짜의 공휴일 |
| `holidays_in_month(year, month)` | 그 달의 공휴일 |
| `holidays_in_year(year)` | 그 해의 공휴일 |
| `holidays_between(start, end)` | 두 `YYYYMMDD` 정수 사이의 공휴일. 양 끝을 포함한다 |
| `is_covered(year)` | 데이터에 있는 연도인지 여부 |
| `FIRST_YEAR`, `LAST_YEAR` | 데이터의 첫 연도와 마지막 연도 (v0.1.0 은 2004, 2028) |

목록 함수는 `&'static [Holiday]` 를 날짜순으로 돌려준다. `Holiday` 에는 `locdate`(`YYYYMMDD`), `name`, `is_holiday`(공공기관 휴일 여부)와 `year()`, `month()`, `day()` 가 있다.

전체 레퍼런스: [docs.rs/holiday-kr](https://docs.rs/holiday-kr) (한국어).

### 알아 둘 점

- **주말이라는 이유만으로 공휴일이 되지는 않는다.** 영업일을 계산하려면 요일을 따로 확인한다.
- **근로자의 날(5월 1일)은 2026년부터만 데이터에 있다.** 그 전 연도의 급여를 계산한다면 직접 처리해야 한다.
- **빈 목록의 뜻은 두 가지다.** 데이터에 없는 연도를 넣어도 목록 함수는 빈 슬라이스를 돌려준다. "공휴일 없음"과 구분하려면 `is_covered` 를 쓴다.
- **날짜가 올바른지는 검사하지 않는다.** 데이터에 있는 연도라면 2월 30일처럼 없는 날짜에도 `Some(false)` 를 돌려준다.
- **이름보다 날짜로 비교한다.** 명칭은 연도마다 다를 수 있다(`석가탄신일`, 이후 `부처님오신날`). 통일한 명칭은 세 가지뿐이다: `기독탄신일` → `성탄절`, `노동절` → `근로자의 날`, `신정` → `1월1일`.

## 데이터 갱신

임시공휴일은 갑자기 발표될 때가 많다. [매주 도는 작업](.gitea/workflows/update-data.yml)이 공식 데이터를 받아 바뀐 내용이 있으면 PR 을 열고, 이 PR 을 머지하면 새 패치 버전이 배포된다.

이미 빌드한 프로그램에는 빌드할 때의 데이터가 그대로 남는다. 새 공휴일을 반영하려면 업데이트한 뒤 다시 빌드한다.

```sh
cargo update -p holiday-kr
```

## 기여

이슈와 PR 을 환영한다. 이 GitHub 레포는 미러라서, 받아들인 PR 은 여기서 머지하지 않고 원본 레포에 반영한다. 보내기 전에 `cargo test --workspace` 를 실행한다. `src/data.rs` 는 직접 고치지 않는다. `cargo run -p gen` 으로 생성하는 파일이며, 이때 `DATA_GO_KR_SERVICE_KEY` 에 data.go.kr 키가 필요하다.

## 라이선스

[Apache License 2.0](LICENSE-APACHE) 과 [MIT](LICENSE-MIT) 중 원하는 쪽을 선택할 수 있다.

공휴일 데이터: 한국천문연구원 특일 정보, [공공데이터포털](https://www.data.go.kr/data/15012690/openapi.do) 제공.
