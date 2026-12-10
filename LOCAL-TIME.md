# local-time パッケージの説明（SILVER-HAIRED lisp / 0.4.0）

日付と時刻を扱うパッケージです。Quicklisp の **local-time** の、よく使う所を Java の `java.time` で作りました。
関数の名前と引数は本家に合わせてあります。実装は `shlisp4/runtime/src/main/java/io/github/shlisp/rt/StdLocalTime.java`、
設計の記録は `REDESIGN-0.4.md` 94章（@ の表示は 113章）、テストは `shlisp4/bin/ci/localtime1.txt` です。

- パッケージ名は `local-time`（別名なし）。`cl-user` は use していないので、`local-time:now` のように書きます。
- 許可（`--allow-…`）は要りません。計算だけで、ファイルやネットは使いません。

---

## 1. 値の型

値はラップせず、Java のオブジェクトそのままです。

| 本家での呼び名 | 本lisp の値 | 表示 |
|---|---|---|
| timestamp（時の点） | `java.time.Instant` | `@2026-12-10T01:09:00Z`（prin1・`~S`）、`2026-12-10T01:09:00Z`（princ・`~A`） |
| タイムゾーン | `java.time.ZoneId` | `#<timezone Asia/Tokyo>` |
| 日付だけ | `java.time.LocalDate` | `2026-12-10` |
| 時刻だけ | `java.time.LocalTime` | `10:09:00` |
| ゾーンなしの日時 | `java.time.LocalDateTime` | `2026-12-10T10:09` |

- timestamp を作る関数（`now`・`encode-timestamp`・`parse-timestring` など）は、いつも **Instant** を返します。Instant の表示はいつも UTC（末尾の `Z`）です。
- **本lisp の足し**: ほとんどの関数に LocalDate・LocalTime・LocalDateTime も渡せます。`timestamp+` などは渡した物と同じクラスを返します（LocalDate に 1 日足すと LocalDate）。日付だけの物に時刻を聞くとエラーです。
- OffsetDateTime・ZonedDateTime も時の点として受け取ります。
- `@2026-...` は読み直せません（読み手はシンボルとして読みます）。

### タイムゾーンの指定

`:timezone` を受け取る関数では、次のどれも使えます。

```lisp
(local-time:find-timezone-by-location-name "Asia/Tokyo")  ; ZoneId
local-time:+utc-zone+                                     ; UTC
"Asia/Tokyo"                                              ; 文字列でもよい（本lisp の足し）
```

`:timezone` を省くと `local-time:*default-timezone*`（起動した PC のゾーン）を使います。これはスペシャル変数なので、`let` で一時的に変えられます。

```lisp
(let ((local-time:*default-timezone* local-time:+utc-zone+))
  (local-time:to-rfc3339-timestring (local-time:now)))
```

`:offset` を受け取る関数では、UTC からのずれを **秒** で渡せます（日本は `32400`）。`:offset` は `:timezone` より優先です。

---

## 2. 今の時刻

### `(local-time:now)`
今の時刻を Instant で返します。

```lisp
(local-time:now)   ; => @2026-12-10T01:09:00.123456Z
```

### `(local-time:today)`
今日の **UTC の 0 時** を返します（本家と同じ。日本の 0 時ではありません）。
日本の今日が欲しい時は `timestamp-to-local-date` を使います。

```lisp
(local-time:timestamp-to-local-date (local-time:now) :timezone "Asia/Tokyo")  ; => 2026-12-10
```

---

## 3. 作る・ばらす

### `(local-time:encode-timestamp nsec sec min hour day month year &key timezone offset)`
部分から Instant を作ります。引数の順は **小さい方から**（ナノ秒が先、年が最後）です。

```lisp
;; 2026-12-10 10:09:00 日本時間
(local-time:encode-timestamp 0 0 9 10 10 12 2026 :timezone "Asia/Tokyo")
;; => @2026-12-10T01:09:00Z
```

- ない日付（2 月 31 日など）はエラーです。
- `:into` は使えません（Instant は書き換えられないため。エラーになります）。

### `(local-time:decode-timestamp ts &key timezone offset)`
timestamp を 11 個の値（多値）にばらします。

| 順 | 値 |
|---|---|
| 0 | ナノ秒 |
| 1 | 秒 |
| 2 | 分 |
| 3 | 時 |
| 4 | 日 |
| 5 | 月 |
| 6 | 年 |
| 7 | 曜日（0 が日曜、6 が土曜） |
| 8 | 夏時間なら `t`、でなければ `nil` |
| 9 | UTC からのずれ（秒） |
| 10 | ゾーンの略称（`"JST"` など） |

```lisp
(local-time:decode-timestamp (local-time:parse-timestring "2026-12-10T01:00:00Z")
                             :timezone "Asia/Tokyo")
;; => 0 0 0 10 10 12 2026 4 nil 32400 "JST"

(multiple-value-list (local-time:decode-timestamp ts :timezone "Asia/Tokyo"))  ; リストにする
```

LocalDate を渡すと、時・分・秒は 0、夏時間・ずれ・略称は `nil` になります。

---

## 4. 部分を取り出す

| 関数 | 返す物 | キーワード |
|---|---|---|
| `(local-time:timestamp-year ts)` | 年 | `:timezone` |
| `(local-time:timestamp-month ts)` | 月（1〜12） | `:timezone` |
| `(local-time:timestamp-day ts)` | 日 | `:timezone` |
| `(local-time:timestamp-hour ts)` | 時（0〜23） | `:timezone` |
| `(local-time:timestamp-minute ts)` | 分 | `:timezone` |
| `(local-time:timestamp-second ts)` | 秒 | `:timezone` |
| `(local-time:timestamp-millisecond ts)` | ミリ秒（0〜999） | なし |
| `(local-time:timestamp-microsecond ts)` | マイクロ秒（0〜999999） | なし |
| `(local-time:timestamp-day-of-week ts)` | 曜日（0 が日曜） | `:timezone` `:offset` |

```lisp
(local-time:timestamp-hour (local-time:now) :timezone "Asia/Tokyo")   ; => 10
```

時と日はゾーンで変わるので、`:timezone` を書いておくと、どの PC でも同じ答えになります。

### `(local-time:days-in-month month year)`
その月の日数です。引数は **月が先** です。

```lisp
(local-time:days-in-month 2 2024)   ; => 29
```

---

## 5. 秒数との行き来

| 関数 | 中身 |
|---|---|
| `(local-time:unix-to-timestamp sec &key nsec)` | 1970-01-01 UTC からの秒 → Instant |
| `(local-time:timestamp-to-unix ts)` | Instant → 1970-01-01 UTC からの秒 |
| `(local-time:universal-to-timestamp sec &key nsec)` | universal time（1900-01-01 UTC からの秒。CL の `get-universal-time` と同じ）→ Instant |
| `(local-time:timestamp-to-universal ts)` | Instant → universal time |

```lisp
(local-time:timestamp-to-unix (local-time:parse-timestring "2026-12-10T00:00:00Z"))  ; => 1796860800
(local-time:unix-to-timestamp 0)                                                       ; => @1970-01-01T00:00:00Z
```

LocalDate などは時の点ではないので、ここには渡せません（先に `to-timestamp` で Instant にします）。

---

## 6. 足す・引く

### `(local-time:timestamp+ ts amount unit &optional timezone offset)`
### `(local-time:timestamp- ts amount unit &optional timezone offset)`

`amount` は整数です。`unit` は次のキーワードです。

| unit | 意味 |
|---|---|
| `:nsec` `:usec`※ `:msec`※ `:sec` | ナノ秒・マイクロ秒・ミリ秒・秒 |
| `:minute` `:hour` | 分・時 |
| `:day` `:week`※ `:month` `:year` | 日・週・月・年 |

※は本lisp の足し（本家にない）。

```lisp
(local-time:timestamp+ (local-time:now) 1 :day)
(local-time:timestamp- (local-time:now) 3 :hour)

;; 月末の扱い: 1 月 31 日 + 1 か月 = 2 月の末日
(local-time:timestamp+ (local-time:timestamp-to-local-date (local-time:parse-timestring "2026-01-31"))
                       1 :month)   ; => 2026-02-28
```

- `:day` 以上は、そのゾーンの暦で数えます。夏時間の始まる日は、1 日足すと 23 時間になります。ゾーンは `&optional` の 4 番目の引数で渡します（キーワードではありません）。
- LocalDate に `:hour` を足すなど、その型にない単位はエラーです。

---

## 7. 比べる

| 関数 | 中身 |
|---|---|
| `(local-time:timestamp< a b ...)` | 並んだ隣どうしが全部 `<` なら `t` |
| `timestamp<=` `timestamp>` `timestamp>=` `timestamp=` | 同じように |
| `(local-time:timestamp/= a b ...)` | どの 2 つも違えば `t` |
| `(local-time:timestamp-maximum a b ...)` | いちばん後の物 |
| `(local-time:timestamp-minimum a b ...)` | いちばん前の物 |

```lisp
(local-time:timestamp< (local-time:parse-timestring "2026-01-01")
                       (local-time:now))   ; => t
```

- 時の点どうし（Instant・OffsetDateTime・ZonedDateTime）は、ゾーンが違っても比べられます。
- LocalDate どうし・LocalTime どうし・LocalDateTime どうしも比べられます。
- **LocalDate と Instant のように、種類の違う物はエラー** です（ゾーンが分からないため）。
- 同じ時刻かどうかは `equal` ではなく `timestamp=` で調べます。

---

## 8. 差を求める

### `(local-time:timestamp-difference a b)`
`a - b` を **秒** で返します。ナノ秒が 0 なら整数、でなければ double です（本家と同じ）。

```lisp
(local-time:timestamp-difference (local-time:parse-timestring "2026-12-10")
                                 (local-time:parse-timestring "2026-12-09T12:00:00Z"))
;; => 43200
```

LocalDate どうしなら日数 × 86400 です。

### `(local-time:timestamp-whole-year-difference a b)`
`a` と `b` の間の、まるまるの年数です（年齢の計算などに）。

---

## 9. 一部を最小・最大にする

### `(local-time:timestamp-minimize-part ts part &key timezone)`
### `(local-time:timestamp-maximize-part ts part &key timezone)`

`part` とそれより小さい部分を、いちばん小さい値（大きい値）にします。`part` は `:nsec :sec :min :hour :day :month` です。

```lisp
;; その日の 0 時（日本時間）
(local-time:timestamp-minimize-part (local-time:now) :hour :timezone "Asia/Tokyo")

;; その月の終わり（31 日 23:59:59.999999999 など）
(local-time:timestamp-maximize-part (local-time:now) :day :timezone "Asia/Tokyo")
```

`:into` は使えません（エラーになります）。

---

## 10. 文字列に書く

### `(local-time:format-timestring dest ts &key format timezone)`

- `dest` が `nil` なら文字列を返します。`t` なら `*standard-output*` に、ストリームならそこに書きます（書いた文字列も返します）。
- `:format` を省くと ISO 8601 の形です。LocalDate なら日付だけ、LocalTime なら時刻だけになります。

```lisp
(local-time:format-timestring nil (local-time:now) :timezone "Asia/Tokyo")
;; => "2026-12-10T10:09:00.123456+09:00"
```

#### 書式（`:format`）の書き方

書式は **リスト** です。中に次の物を並べます。

| 要素 | 意味 |
|---|---|
| `"文字列"` | そのまま書く |
| `#\-` などの文字 | そのまま書く |
| `:year` などのキーワード | その部分を書く |
| `(:year 4)` | 4 けたになるまで前に `0` を足す |
| `(:day 2 #\space)` | 2 けたになるまで前に空白を足す |

```lisp
(local-time:format-timestring nil (local-time:now) :timezone "Asia/Tokyo"
  :format '((:year 4) "年" (:month 2) "月" (:day 2) "日"))
;; => "2026年12月10日"
```

使えるキーワード:

| キーワード | 例 |
|---|---|
| `:year` `:short-year` | `2026` `26` |
| `:month` `:long-month` `:short-month` | `12` `December` `Dec` |
| `:day` `:day-of-year` | `10` `344` |
| `:hour` `:hour12` `:ampm` | `22` `10` `pm` |
| `:min` `:sec` | `9` `0` |
| `:msec` `:usec` `:nsec` | ミリ秒・マイクロ秒・ナノ秒 |
| `:weekday` | 曜日の数（0 が日曜） |
| `:long-weekday` `:short-weekday` `:minimal-weekday` | `Thursday` `Thu` `Th` |
| `:iso-week-year` `:iso-week-number` `:iso-week-day` | ISO の週（週の日は 1 が月曜） |
| `:gmt-offset` `:gmt-offset-hhmm` `:gmt-offset-or-z` | `+09:00` `+0900` `+09:00`（UTC なら `Z`） |
| `:timezone` | `JST` |

曜日と月の名前は英語です。`:ampm` は小文字です。

#### 用意してある書式（定数）

| 定数 | 例 |
|---|---|
| `local-time:+iso-8601-format+`（`+rfc3339-format+` も同じ） | `2026-12-10T10:09:00.123456+09:00` |
| `local-time:+iso-8601-date-format+`（`+rfc3339-format/date-only+` も同じ） | `2026-12-10` |
| `local-time:+iso-8601-time-format+` | `10:09:00.123456` |
| `local-time:+rfc-1123-format+` | `Thu, 10 Dec 2026 15:30:00 +0900` |
| `local-time:+asctime-format+` | `Thu Dec 10 15:30:00 2026` |
| `local-time:+iso-week-date-format+` | `2026-W50-4` |

```lisp
(local-time:format-timestring nil ts :timezone "Asia/Tokyo" :format local-time:+rfc-1123-format+)
```

### `(local-time:format-rfc3339-timestring dest ts &key omit-date-part omit-time-part omit-timezone-part use-zulu timezone)`
RFC 3339 の形で書きます。

- `:omit-date-part t` で日付を、`:omit-time-part t` で時刻を省きます（時刻を省くとずれも省きます）。
- `:use-zulu` は既定で `t`。UTC の時に `+00:00` ではなく `Z` と書きます。

```lisp
(local-time:format-rfc3339-timestring nil ts :timezone "Asia/Tokyo" :omit-time-part t)  ; => "2026-12-10"
```

### `(local-time:to-rfc3339-timestring ts)`
`*default-timezone*` で RFC 3339 の文字列にします。

---

## 11. 文字列から読む

### `(local-time:parse-timestring s &key fail-on-error offset start end)`

次の形の文字列を読んで Instant を返します。

```
YYYY-MM-DD[Thh:mm[:ss[.小数]]][Z または ±hh[:mm]]
```

- 日付と時刻の間は `T` か空白。
- ずれが書いてなければ `:offset`（秒）を使います。`:offset` もなければ **UTC** です（PC のゾーンではありません）。
- 読めない時はエラー。`:fail-on-error nil` なら `nil` を返します。
- `:start` `:end` で文字列の一部だけを読めます。
- 時刻だけの文字列（`"10:00"`）は読めません。200 文字より長い文字列も読みません。

```lisp
(local-time:parse-timestring "2026-12-10T15:30:00+09:00")     ; => @2026-12-10T06:30:00Z
(local-time:parse-timestring "2026-12-10")                    ; => @2026-12-10T00:00:00Z
(local-time:parse-timestring "2026-12-10T15:30" :offset 32400) ; 日本時間として読む
(local-time:parse-timestring "hello" :fail-on-error nil)       ; => nil
```

---

## 12. タイムゾーン

### `(local-time:find-timezone-by-location-name name)`
`"Asia/Tokyo"` のような名前から ZoneId を返します。ない名前は `nil` です。

```lisp
(local-time:find-timezone-by-location-name "Asia/Tokyo")   ; => #<timezone Asia/Tokyo>
```

### 変数と定数

| 名前 | 中身 |
|---|---|
| `local-time:*default-timezone*` | 起動した PC のゾーン（スペシャル変数） |
| `local-time:+utc-zone+` | UTC |
| `local-time:+gmt-zone+` | GMT |

---

## 13. LocalDate などとの行き来（本lisp の足し）

本家にはない関数です。

| 関数 | 中身 |
|---|---|
| `(local-time:to-timestamp x &key timezone)` | LocalDate（その日の 0 時）・LocalDateTime を、ゾーンで Instant にする。Instant などはそのまま |
| `(local-time:timestamp-to-local-date ts &key timezone)` | → LocalDate |
| `(local-time:timestamp-to-local-date-time ts &key timezone)` | → LocalDateTime |
| `(local-time:timestamp-to-local-time ts &key timezone)` | → LocalTime |

```lisp
(local-time:timestamp-to-local-date (local-time:now) :timezone "Asia/Tokyo")    ; => 2026-12-10
(local-time:to-timestamp (local-time:timestamp-to-local-date (local-time:now) :timezone "Asia/Tokyo")
                         :timezone "Asia/Tokyo")                               ; 日本の今日の 0 時
```

---

## 14. 本家にあって、作っていない物

- `with-decoded-timestamp`（マクロ）
- `*clock*`・`clock-now`
- `:into`（Instant は書き換えられないので、渡すとエラー）
- `@2026-...` を読むリーダーマクロ（`enable-read-macros`）
- `timestamp` の型（`typep`）
- `:day-of-week` の足し算
- `+month-names+` などの配列、`timestamp-decade` など

## 15. 本家と同じか確かめていない所

- `:ampm` の大文字小文字（今は `am`・`pm`）
- `:timezone` の略称の出し方
- `format-timestring` の戻り値（今は書いた文字列）
- `parse-timestring` の細かい書き方
