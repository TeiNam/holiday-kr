<div align="center">

# holiday-kr

**APIキーも通信もなしで、Rustから韓国の祝日を確認**

[![CI](https://github.com/TeiNam/holiday-kr/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TeiNam/holiday-kr/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/holiday-kr)](https://crates.io/crates/holiday-kr)
[![docs.rs](https://img.shields.io/docsrs/holiday-kr)](https://docs.rs/holiday-kr)
[![License](https://img.shields.io/crates/l/holiday-kr)](#ライセンス)

![Rust](https://img.shields.io/badge/Rust-1.85%2B-000000?logo=rust&logoColor=white)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/teinam)

[Quick Start](#quick-start) · [使用例](#使用例) · [API](#api) · [データの更新](#データの更新) · [変更履歴](CHANGELOG.md)

[English](README.md) · [한국어](README.ko.md) · **日本語**

</div>

```rust
use holiday_kr::is_holiday;

assert_eq!(is_holiday(2027, 2, 9), Some(true)); // 旧正月の振替休日
assert_eq!(is_holiday(2027, 2, 10), Some(false)); // 普通の水曜日
assert_eq!(is_holiday(1999, 1, 1), None); // データにない年
```

holiday-kr は、ある日付が韓国の祝日かどうかを判定します。公式データをクレートに組み込んであるため、スケジューラーや給与計算、予約処理のコードから、実行時に政府の API を呼ばずに日付を確認できます。

## 特長

- **準備がいらない。** API キーも、実行時の通信も、依存クレートもありません。
- **計算しにくい祝日も入っている。** 旧暦の祝日、振替休日（대체공휴일）、臨時の祝日（임시공휴일）、選挙日をすべて含みます。
- **過去の年も当時の基準で正しい。** 年ごとに、その年に適用された祝日が入っています。制憲節（제헌절）は 2007 年まであり、その後なくなって、2026 年から再び含まれます。
- **「不明」を「いいえ」にしない。** データにない年では、`is_holiday` は `false` ではなく `None` を返します。
- **公式データを毎週確認。** 韓国天文研究院（KASI）のデータを使っています。

## Quick Start

Rust 1.85 以降が必要です。Cargo プロジェクトで実行します。

```sh
cargo add holiday-kr
```

次のコードを `src/main.rs` に書き、`cargo run` を実行します。

```rust
use holiday_kr::holidays_in_month;

fn main() {
    for h in holidays_in_month(2027, 2) {
        println!("{}-{:02}-{:02}  {}", h.year(), h.month(), h.day(), h.name);
    }
}
```

振替休日を含む旧正月（설날）の連休が表示されます。

```text
2027-02-06  설날
2027-02-07  설날
2027-02-08  설날
2027-02-09  대체공휴일(설날)
```

## 使用例

**その日の祝日の名称を取得する。** 1 日に複数ある場合もあります。2025 年は釈迦誕生日とこどもの日が同じ日でした。

```rust
use holiday_kr::holidays_on;

let names: Vec<_> = holidays_on(2025, 5, 5).iter().map(|h| h.name).collect();
assert_eq!(names, ["부처님오신날", "어린이날"]);
```

**期間内の祝日を取り出す。** 両端の日付を含みます。

```rust
use holiday_kr::holidays_between;

let chuseok = holidays_between(20270914, 20270916);
assert_eq!(chuseok.len(), 3);
```

**データにない年なら処理を止める。** 平日として扱ってしまうのを防ぎます。

```rust
use holiday_kr::is_holiday;

fn is_day_off(year: u16, month: u8, day: u8) -> Result<bool, String> {
    is_holiday(year, month, day).ok_or_else(|| format!("{year} 年の祝日データがありません"))
}

assert_eq!(is_day_off(2027, 12, 25), Ok(true));
assert!(is_day_off(1999, 12, 25).is_err());
```

## API

| 項目 | 戻り値 |
|---|---|
| `is_holiday(year, month, day)` | `Option<bool>`。データにない年なら `None` |
| `holidays_on(year, month, day)` | その日の祝日 |
| `holidays_in_month(year, month)` | その月の祝日 |
| `holidays_in_year(year)` | その年の祝日 |
| `holidays_between(start, end)` | 2 つの `YYYYMMDD` 整数の間の祝日。両端を含む |
| `is_covered(year)` | データにある年かどうか |
| `FIRST_YEAR`, `LAST_YEAR` | データの最初の年と最後の年（v0.1.0 では 2004 と 2028） |

一覧を返す関数は、`&'static [Holiday]` を日付順で返します。`Holiday` には `locdate`（`YYYYMMDD`）、`name`、`is_holiday`（公的機関の休日かどうか）と、`year()`、`month()`、`day()` があります。

詳細なリファレンス：[docs.rs/holiday-kr](https://docs.rs/holiday-kr)（韓国語）。

### 知っておきたいこと

- **土日は、それだけでは祝日になりません。** 営業日を求める場合は、曜日を別に確認してください。
- **勤労者の日（근로자의 날、5 月 1 日）は 2026 年以降のデータにだけあります。** それより前の年の給与を計算する場合は、自分で処理してください。
- **空の一覧には 2 つの意味があります。** データにない年を渡しても、一覧を返す関数は空のスライスを返します。「祝日なし」と区別するには `is_covered` を使います。
- **日付の妥当性は検査しません。** データにある年なら、2 月 30 日のような存在しない日付にも `Some(false)` を返します。
- **名称ではなく日付で比較してください。** 名称は韓国語で、年によって異なることがあります（`석가탄신일`、のちに `부처님오신날`）。統一している名称は 3 つだけです：`기독탄신일` → `성탄절`、`노동절` → `근로자의 날`、`신정` → `1월1일`。

## データの更新

臨時の祝日は、直前に発表されることがよくあります。[毎週実行されるジョブ](.gitea/workflows/update-data.yml)が公式データを取得し、変更があればプルリクエストを作成します。それをマージすると、新しいパッチバージョンが公開されます。

ビルド済みのプログラムには、ビルド時のデータが残ります。新しい祝日を反映するには、更新してから再ビルドしてください。

```sh
cargo update -p holiday-kr
```

## コントリビュート

Issue とプルリクエストを歓迎します。この GitHub リポジトリはミラーのため、採用したプルリクエストはここでマージせず、元のリポジトリに反映します。送る前に `cargo test --workspace` を実行してください。`src/data.rs` は手で編集しないでください。`cargo run -p gen` で生成するファイルで、生成には data.go.kr のキーを `DATA_GO_KR_SERVICE_KEY` に設定する必要があります。

## ライセンス

[Apache License 2.0](LICENSE-APACHE) と [MIT](LICENSE-MIT) のどちらかを選んで利用できます。

祝日データ：韓国天文研究院の特日情報（한국천문연구원 특일 정보）、[韓国の公共データポータル](https://www.data.go.kr/data/15012690/openapi.do)提供。
