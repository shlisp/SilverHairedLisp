# Silver haired lisp で Lisp を書く AI のための仕様


★作者注 : この文章は、 version 0.3.0をリリースした後のソースについて書かれています。
           １８章と２２章は、version 0.3.0には含まれていません。




この文書は、本lisp の Lisp のコードを AI に書いてもらう時に、AI に読ませるための物です。
今の動き（AS-IS）を書いています。2026-11-27 に shlisp4（0.4.0 の開発版）で動かして確かめました。

---

## 0. AI へのお願い（まずここを守る）

本lisp は Common Lisp（CL）に近いですが、**CL と違う所がたくさんあります**。CL の知識だけで書くと動きません。

1. **cons は書き換えられない。** `(setf (car x) ...)`・`(setf (cdr x) ...)`・`rplaca`・`nconc`・`nreverse` などは使わない。新しいリストを作って返す。
2. **偽は `nil` と Java の `null`（表示は `%null`）だけ。** `0`・`""`・空のベクタ `[]` は真。
3. **シンボルは大文字・小文字を区別する。** `'Foo` と `'foo` は別のシンボル。読む時に大文字にしない。表示も書いたとおり。
4. **数は Java の決まり。** `(/ 7 2)` は `3`（整数の割り算）。int があふれると回る（`(+ 2147483647 1)` → `-2147483648`）。分数や複素数は別のパッケージ。
5. **CL の標準関数でも、ない物が多い。** 使う前に 3 章の一覧を見る。ない物は 21 章の代わりの書き方を使う。
6. **ファイル・ネット・環境変数・外のプログラムには、起動の時の許可が要る**（18 章）。
7. 開発中の機能（22 章）は、変わることがある。

---

## 1. 起動・読み込み・テスト

```
./shlm.sh                      対話（REPL）。プロンプトは  cl-user >>
./shlm.sh file.lisp            file.lisp を load してから REPL
./shlm.sh -A                   全部を許可して起動（開発とテスト用。18 章）
```

- REPL は、値を表示した次の行に、その値の Java のクラスを表示する（例: `3` の次に `java.lang.Integer`）。
- `(load "a.lisp")` でファイルを読む。相対パスは `*default-pathname-defaults*`（起動したフォルダ）から。
- `(exit)` か `(uiop:quit)` で終わる。

### テスト

```lisp
;; test.txt
(assert-true "add-1" (= (+ 1 2) 3))
(assert-true "str-1" (equal (string-upcase "ab") "AB"))
(assert-false "not-1" (null 1))

;; REPL で
(test-file "test.txt")   ; → {:test-success 2 :test-fail nil :test-debugger nil}
```

- `assert-true` と `assert-false` は、1 つ目に名前（文字列）、2 つ目に式を書く。
- エラーが起きるかどうかを確かめる時は、`handler-case` で包んで、`assert-true` の中に書く。

```lisp
(assert-true "err-1" (eq (handler-case (car 1) (type-error () 'te)) 'te))
```

---

## 2. 真と偽

| 値 | 真か偽か |
|---|---|
| `nil`、`'()` | 偽 |
| Java の `null`（表示は `%null`。Java のメソッドが null を返した時など） | 偽 |
| `t`、`0`、`""`、`[]`、`#()` など、ほかの全部 | 真 |

- Java のメソッドが `boolean` を返すと、`t` か `nil` になる（`(.isEmpty list)` → `nil`）。なので `if` でそのまま使える。
- Lisp の真偽を Java の `Boolean` にするのは `(ext:->java-bool x)`。Java の `Boolean.FALSE` のオブジェクトは**真**として扱われる（偽は nil と null だけ）。

---

## 3. 使える物の一覧（common-lisp パッケージ）

ここにない CL の関数・マクロは、**ない**と考える。

**特殊形式・マクロ**

`and or not if when unless cond case progn prog1 prog2 let let* setq setf lambda function quote backquote（` , ,@）
defun defmacro defvar defparameter flet labels block return return-from catch throw unwind-protect
do do* dolist dotimes loop incf decf push pop multiple-value-bind multiple-value-call multiple-value-list multiple-value-prog1 nth-value
handler-case handler-bind restart-case with-simple-restart ignore-errors
defpackage in-package eval-when declare declaim the with-open-file with-output-to-string`

本lisp だけの物: `while`（`(while 条件 本体...)`）、`new`（Java。17 章）。

**関数**

- リスト: `car cdr`（`caar`〜`cddddr`）`cons list list* append copy-list first`〜`tenth rest last nth nthcdr endp length reverse member assoc find find-if position position-if count count-if remove remove-if remove-if-not mapcar mapc reduce every some sort stable-sort`
- 述語: `atom consp listp null symbolp keywordp stringp characterp numberp integerp floatp rationalp complexp functionp hash-table-p arrayp vectorp simple-vector-p packagep pathnamep streamp boundp fboundp eq eql equal`
- 数: `+ - * / = /= < > <= >= 1+ 1- abs max min mod rem evenp oddp zerop plusp minusp ash logand logior logxor lognot logeqv logtest logbitp logcount integer-length numerator denominator realpart imagpart complex`
- 文字: `char char-code code-char char-upcase char-downcase char-equal char= char/= char< char> char<= char>= alpha-char-p alphanumericp upper-case-p lower-case-p digit-char-p digit-char`
- 文字列: `string string= string/= string< string> string<= string>= string-equal string-lessp string-greaterp string-not-equal string-not-greaterp string-not-lessp string-upcase string-downcase string-capitalize string-trim string-left-trim string-right-trim subseq concatenate elt search parse-integer schar`
- 配列: `make-array vector aref svref row-major-aref array-dimension array-dimensions array-rank array-total-size array-in-bounds-p array-row-major-index`
- ハッシュ: `make-hash-table gethash remhash clrhash maphash hash-table-count`
- 関数・評価: `apply funcall eval compile macroexpand macroexpand-1 macro-function symbol-function symbol-value makunbound values values-list gensym`
- シンボル・パッケージ: `symbol-name symbol-package intern find-symbol export import shadow use-package make-package find-package package-name package-nicknames package-use-list list-all-packages`
- 出力: `print prin1 princ terpri fresh-line write-string write-line write-char format prin1-to-string princ-to-string finish-output force-output make-string-output-stream get-output-stream-string`
- 読む: `read read-from-string load`
- コンディション: `error cerror warn signal invoke-debugger break abort continue muffle-warning store-value use-value invoke-restart invoke-restart-interactively compute-restarts find-restart restart-name`
- ファイル: `probe-file merge-pathnames pathname-name pathname-type pathnamep`
- そのほか: `describe sleep get-internal-real-time`

**変数**: `*package* *standard-output* *default-pathname-defaults* *load-pathname* *load-truename* *gensym-counter*`

---

## 4. 数

| 書き方 | 値（Java のクラス） |
|---|---|
| `1` | `Integer` |
| `3000000000` | `Long`（int に入らない数） |
| `12345678901234567890` | `BigInteger`（long に入らない数） |
| `1.5`（`1.5d0`） | `Double`。表示は `1.5d0` |
| `1.5f0` | `Float`。表示は `1.5` |
| `1/3` | 分数（ratio パッケージ用） |
| `#c(1 2)` | 複素数（complex パッケージ用） |

- core の `+ - * /` は int・long・float・double だけ。**あふれると回る**（`(* 2147483647 2)` → `-2`）。int と long を混ぜると long、整数と小数を混ぜると double。
- **`/` は整数どうしなら整数の割り算**（`(/ 7 2)` → `3`、`(/ 1 3)` → `0`）。小数がほしい時は `(/ 7.0 2)` → `3.5d0`。
- 0 で割ると `division-by-zero`。
- **CL の `floor round truncate ceiling sqrt expt exp float random` は common-lisp にない。** `java-math` パッケージ（Java の `Math`）を使う:

```lisp
(java-math:floor 7.5)       ; → 7.0d0
(java-math:sqrt 2)          ; → 1.4142135623730951d0
(java-math:pow 2 10)        ; → 1024.0d0
(java-math:floor-div 7 2)   ; → 3
(java-math:floor-mod -7 2)  ; → 1
(java-math:random)          ; → 0 以上 1 未満の double
(java-math:round 2.5)       ; → 3（Java の Math.round）
```

  `java-math` の関数: `abs acos asin atan atan2 cbrt ceil copy-sign cos cosh exp expm1 floor floor-div floor-mod hypot log log10 log1p pow random rint round signum sin sinh sqrt tan tanh to-degrees to-radians` など（Java の `Math` と同じ名前をハイフンでつないだ物）。
- 型を変える: `ext:->int ext:->long ext:->double ext:->float ext:->bigint`（`(ext:->int 3000000000)` は回って `-1294967296`）。
- 大きい整数: `java-bigint` パッケージ（`add subtract multiply divide mod rem compare = < > <= >= /=`）。`(java-bigint:add 12345678901234567890 1)`。
- 分数: `ratio` パッケージ（`add subtract multiply divide negate reciprocal compare to-double = < >` など）。`(ratio:add 1/3 1/6)` → `1/2`。
- 複素数: `complex` パッケージ（`add subtract multiply divide abs phase conjugate exp log sqrt sin cos tan =` など）。

---

## 5. シンボルとキーワード

- **大文字・小文字を区別する。** `(eq 'abc 'ABC)` → `nil`。`(symbol-name 'Hello)` → `"Hello"`。
- キーワード `:a` は自分自身に評価される。`(eq :a :a)` → `t`。
- `(intern "XYZ")` は `XYZ`（大文字のまま）を作る。
- `t` と `nil` は common-lisp のシンボル。

---

## 6. リスト（書き換えられない）

- **cons は不変。** `(setf (car x) 9)` はエラー:
  `program-error: setf: cons is immutable in this lisp, can not change (car x) (make a new list instead)`
- 破壊的な関数（`nreverse nconc rplaca rplacd delete mapcan` など）はない。
- **`sort` と `stable-sort` は新しいリストを返す。元のリストは変わらない。** 必ず戻り値を使う。

```lisp
(let ((x (list 3 1 2)))
  (sort x #'<)     ; → (1 2 3)
  x)               ; → (3 1 2)  元のまま
(setq x (sort x #'<))   ; こう書く
```

- 変数の中身を入れ替えるのは問題ない（`push`・`pop`・`setq`・`incf` は変数を書き換えるだけ）。

```lisp
(let ((x (list 1 2 3))) (push 0 x) x)   ; → (0 1 2 3)
```

---

## 7. 文字と文字列

- 文字列は Java の `String`（変更できない）。文字は `#\a`。
- **文字の名前は `#\Space`（`#\space`）だけ確かめた。`#\Newline`・`#\newline`・`#\Tab` は読めない（読む時にエラー）。** 改行は `(format nil "~%")`、文字なら `(code-char 10)`・`(code-char 9)`。
- `(char "abc" 1)` → `#\b`、`(subseq "hello" 1 3)` → `"el"`、`(concatenate 'string "a" "b")` → `"ab"`。
- 位置は Java の char の位置（UTF-16）。
- `(search "ab" "xxabyab")` → `2`（文字列・リスト・ベクタに使える）。
- 文字列をつなぐのに便利な `(ext:str "a" 1 :k)` → `"a1:k"`（`princ` した形をつなぐ）。
- Java のメソッドも使える: `(.length "abc")` → `3`、`(.toUpperCase "abc")`、`(.substring "hello" 1 3)`、`(.contains "abc" "b")` → `t`。
- **分割（split）の関数はない。** 行に分けるなら Java を使う:

```lisp
(ext:vec-to-list (.toList (.lines "a
b")))     ; → ("a" "b")
```

---

## 8. ベクタ・配列・`[ ]`・`{ }`

| 書き方 | 何か | 変更 |
|---|---|---|
| `#(1 2 3)`、`(vector 1 2)`、`(make-array 3 :initial-element 0)` | 配列（1 次元はベクタ） | `(setf (aref v 1) 5)`・`(incf (aref v 1))` でできる |
| `(make-array '(2 2) :initial-element 0)` | 多次元配列。表示は `#2A((0 0) (0 0))` | `(setf (aref a 1 1) 5)` |
| `[1 2 3]` | Java の変更できない List（Clojure の書き方） | できない |
| `{:a 1 :b 2}` | Java の変更できない Map | できない |

- `[ ]` には `nth` は使えるが、**`length`・`mapcar`・`dolist` は使えない**（リストではない）。リストにするのは `(ext:vec-to-list v)`。
- `{ }` は `(gethash :a m)` で引ける。
- `(length #(1 2 3))` → `3`。`loop for x across` はベクタと文字列に使える。

---

## 9. ハッシュテーブル

```lisp
(let ((h (make-hash-table :test 'equal)))
  (setf (gethash "a" h) 1)
  (incf (gethash "a" h))
  (push 9 (gethash :b h))
  (list (gethash "a" h) (gethash :b h) (hash-table-count h)))   ; → (2 (9) 2)
```

- 中身は Java の Map（表示は `{}`、クラスは `LinkedHashMap`）。入れた順に `maphash` で回る。
- キーは Java の `equals` で比べる。**`:test` を書かなくても、文字列やリストのキーで引ける。**
- `(gethash k h)` は 2 つの値を返す（値と、あったかどうか）。
- `:key-type` は `:long` と `:int` だけ（ほかはエラー）。
- `alexandria:hash-table-keys`・`alexandria:hash-table-values` が使える。
- `loop ... being the hash-keys of` は**使えない**。`maphash` か `alexandria:hash-table-keys` を使う。

---

## 10. 変数・関数・マクロ

- `defun`・`lambda` の引数: `&optional`（既定値を書ける）・`&rest`・`&key`（既定値を書ける）・`&body`・`&aux`。

```lisp
(funcall (lambda (a &optional (b 10) &rest r) (list a b r)) 1)   ; → (1 10 nil)
(funcall (lambda (&key (a 1) b) (list a b)) :b 2)                ; → (1 2)
```

- `defvar`・`defparameter` はスペシャル変数（動的な束縛）。`let` で束縛し直すと、呼んだ関数からも見える。
- `defmacro` とバッククォート（`` ` `` `,` `,@`）が使える。
- `flet`・`labels`（再帰できる）が使える。
- `(compile 'f)` で関数を Java にコンパイルできる（22 章。開発中）。
- `(defun car ...)` のように **common-lisp の関数を定義し直すとエラー**（`package-error`。自分のパッケージで `:shadow` する）。

---

## 11. 制御

使える: `if when unless cond case`（`otherwise` も）`and or progn prog1 prog2 block return return-from catch throw unwind-protect do do* dolist dotimes while`。

**ない物**: `tagbody`・`go`・`typecase`・`etypecase`・`ecase`・`ccase`・`destructuring-bind`・`prog`・`psetq`・`rotatef`・`shiftf`。

- `dolist`・`dotimes` の 3 つ目（結果）を書ける: `(dotimes (i 3 'end) ...)`。
- `ext:simple-loop` は、キーワードのない `(loop 本体...)` と同じ（0.2.0 の名前）。`return` するまで終わりなく繰り返す。**回数は書けない**（`(ext:simple-loop 3 ...)` の 3 は本体の式なので、止まらない）。回数は `dotimes` か `(loop repeat 3 ...)`。

```lisp
(let ((i 0)) (ext:simple-loop (setq i (+ i 1)) (when (= i 3) (return i))))   ; → 3
```

---

## 12. loop

確かめた物:

```lisp
(loop for i from 1 to 5 collect (* i i))            ; (1 4 9 16 25)
(loop for i from 0 to 10 by 2 collect i)
(loop for i from 3 downto 1 collect i)
(loop for i below 3 do (princ i))
(loop for x in '(1 2 3) sum x)
(loop for x on '(1 2 3) collect x)                  ; ((1 2 3) (2 3) (3))
(loop for (a b) in '((1 2) (3 4)) collect (+ a b))  ; 分解できる
(loop for x across #(1 2 3) collect x)              ; ベクタ・文字列
(loop for x = 1 then (* x 2) repeat 4 collect x)
(loop for x in '(1 2) and y = 10 collect (+ x y))
(loop for x in '(1 2 3 4) when (evenp x) collect x)
(loop for x in '(1 2 3) if (oddp x) collect x else collect 0)
(loop for i from 0 while (< i 3) collect i)
(loop for i from 0 until (> i 2) collect i)
(loop with s = 0 for i from 1 to 3 do (setq s (+ s i)) finally (return s))
(loop for x in '(1 2 3) collect x into r finally (return r))
(loop repeat 2 collect 'x)
(loop (return 5))
```

集める: `collect append sum count maximize minimize thereis always`。

**使えない**: `for ... being`（`the hash-keys of` など）。

---

## 13. format

使える: `~a ~s ~d ~b ~x ~f`（`~5,2f`・`~,3f`）`~e ~c ~% ~& ~{ ~} ~^ ~[ ~; ~] ~:[ ~] ~* ~p ~r`（数を 10 進で）`~:d`（3 けたごとに `,`）`~@a`、幅（`~10a`・`~3d`・`~3,'0d`）。

**使えない**: `~(` `~)`（大文字・小文字の変換）、`~$`、`~w`、`~@r`（ローマ数字にならない）。

- `(format nil ...)` は文字列を返す。`(format t ...)` は標準出力に書く。
- double は `~a` で `1.5d0` と表示される。`d0` を出したくない時は `~f` か `~,2f`。

---

## 14. 入出力とファイル

- 出力: `print prin1 princ terpri fresh-line write-string write-line write-char format`。
- **`read-line` はない。** ファイルは `read`（Lisp の式）か、`uiop:read-file-string`（全部を文字列で）で読む。
- **`with-open-file` は読むだけ。** `(with-open-file (s "a.lisp") (read s))`。`:direction :output` は使えない。
- 書くのは `uiop:write-file-string`:

```lisp
(uiop:read-file-string "data/in.txt")            ; 全部を文字列で
(uiop:write-file-string "out/a.txt" "abc")       ; 上書き
```

- 文字列に書く: `(with-output-to-string (s) (format s "hi ~a" 1))`。
- パス:
  - `(merge-pathnames "util.lisp" *load-truename*)` → 今読んでいるファイルと同じフォルダの util.lisp。
  - **最後の `/` で意味が変わる**（CL と同じ）。`#P"/opt/java25/"` はディレクトリ、`#P"/opt/java25"` は /opt/ のファイル java25。
  - `(uiop:getcwd)` と `*default-pathname-defaults*` は `/` で終わる。`(format nil "~A/x" (uiop:getcwd))` のように `/` を足さない。`(merge-pathnames "x" (uiop:getcwd))` か `(uiop:subpathname (uiop:getcwd) "x")` を使う。
  - `pathname-name`・`pathname-type`: `"foo.tar.gz"` は名前 `"foo.tar"`・型 `"gz"`、`".emacs"` は名前 `".emacs"`・型 nil。
  - `probe-file`・`uiop:file-exists-p`・`uiop:directory-exists-p` は、あれば本当の名前、なければ nil（`--allow-read` が要る）。
  - `make-pathname`・`namestring`・`directory`・`pathname-directory` は**ない**。

---

## 15. コンディション（エラー）

```lisp
(handler-case (error "bad ~a" 1)
  (error (e) (format nil "caught: ~a" e)))                    ; → "caught: bad 1"
(handler-case (error 'type-error :datum 1 :expected-type 'string)
  (type-error () 'te))
(handler-case (/ 1 0) (division-by-zero () 'dz))
(handler-bind ((warning #'muffle-warning)) (warn "w") 'done)
(restart-case (invoke-restart 'my 5) (my (v) (* v 2)))         ; → 10
(ignore-errors (error "x"))                                    ; → nil と コンディション
```

- 型: `condition error warning simple-error simple-warning type-error program-error control-error arithmetic-error division-by-zero cell-error unbound-variable undefined-function package-error parse-error reader-error stream-error file-error access-denied java-exception`。
- `access-denied` は許可がない時（18 章）。`java-exception` は Java の例外。
- **`define-condition` はない。** 自分の型は作れない。上の型を `(error '型 ...)` で使い、メッセージで区別する。
- `type-error-datum` などのアクセサはない。`(format nil "~a" e)` でメッセージを取る。
- 捕まえないエラーは REPL にデバッガを出す。

---

## 16. パッケージ

```lisp
(defpackage :my-app
  (:use :cl)
  (:export #:hello))
(in-package :my-app)
(defun hello () "hi")
(defun helper () 1)
(in-package :cl-user)
(my-app:hello)     ; → "hi"
(my-app::helper)   ; export していない物は ::
```

- `defpackage` のオプション: `:use :export :nicknames :local-nicknames :shadow :import-from :documentation :size`。
- export していない物を `pkg:name` と書くと、**読む時にエラー**（`reader-error: The symbol f2 is not external in package foo (write foo::f2)`）。
- シンボルのパッケージは**読む時に決まる**。cl-user で `car` と書けば common-lisp の car。
- 起動した時のパッケージ: `common-lisp`（`cl`）、`cl-user`（`user`）、`keyword`、`shlisp-extensions`（`ext`）、`uiop`、`alexandria`、`bordeaux-threads`（`bt`）、`lparallel`、`lparallel.queue`、`java-math`、`java-bigint`、`ratio`、`complex`、`dexador`（`dex`）、`cl-cookie`、`defsystem-alpha`。
- `ext` に自分で関数を足して export することはできない（`ext:my-ext` は読む時にエラー）。

---

## 17. Java を使う

```lisp
(new java.util.ArrayList)                       ; インスタンスを作る
(let ((l (new java.util.ArrayList)))
  (.add l 1) (.add l "a")
  (list (.size l) (.isEmpty l) l))              ; → (2 nil [1 "a"])

(java-import '[java.lang Math StringBuilder])   ; クラスの短い名前を使えるようにする
(Math:abs -5)                                   ; static メソッドは  クラス:メソッド
(let ((sb (new StringBuilder)))
  (.append sb "a") (.append sb 1) (.toString sb))   ; → "a1"

(java-import '[java.time LocalDate])
(.getYear (LocalDate:of 2026 11 27))            ; → 2026
```

- インスタンスのメソッドは `(.メソッド オブジェクト 引数...)`。
- static メソッドは、`java-import` してから `(クラス:メソッド 引数...)`。`java.lang.Boolean/FALSE` のような書き方はない。
- Java の値はラップしない。`String`・`Integer`・`Long`・`Double`・`Boolean`・`BigDecimal`・`BigInteger`・`java.time` の日付・`UUID` は、そのまま Lisp の値。
- `boolean` を返すメソッドは `t` / `nil` になる。`null` は `%null`（偽）。
- Java の配列（例: `(.split "a,b" ",")`）は、`ext:vec-to-list` ではリストにできない。`(java-import '[java.util Arrays])` してから `(ext:vec-to-list (.toList (Arrays:stream (.split "a,b" ","))))` → `("a" "b")`。
- 可変長引数のメソッド（`Arrays:asList` など）は、そのままでは呼べない。
- **既定では、使える Java のクラスが決まっている**（JavaGuard）。`java.util.ArrayList`・`java.lang.Math`・`StringBuilder`・`java.time` などは使える。`java.io.File`・`java.lang.System`・`java.nio.file.*`・`java.net.*`・リフレクションは使えない（`access-denied`）。
  クラスを足すのは起動の時の `--allow-java=java.util.Random,java.util.TreeMap`（`-A` なら全部）。

---

## 18. 許可（起動の引数。deno と同じ考え方）

何も書かないで起動すると、危ない所に触れない。触ると `access-denied`。

```
--allow-read[=data,/tmp/in]      ファイルを読む（with-open-file・uiop:read-file-string・probe-file など）
--allow-write[=out]              ファイルを書く・消す（uiop:write-file-string など）
--allow-env[=HOME,LANG]          環境変数（uiop:getenv）
--allow-run[=ls,/usr/bin/jq]     外のプログラム（uiop:run-program）
--allow-net[=example.com,localhost:8080,*.example.com]   ネット（dexador など）
--allow-ffi[=lib,/opt/jars]      jar を読む（22 章の load-system の :depends）
--allow-java=CLASS,...           Java のクラス（17 章）
-A / --allow-all                 全部
```

- `=` の後ろを書かなければ全部、書けばその下（その名前）だけ。相対パスは起動したフォルダから。
- **データのファイルは、起動したフォルダの下でも `--allow-read`・`--allow-write` が要る。**
- Lisp のソース（`load`・`test-file`・`load-system`）は、起動したフォルダの下なら許可なしで読める。

---

## 19. スレッド

スレッドは Java の仮想スレッド。

```lisp
(let ((th (bt:make-thread (lambda () (+ 1 2)) :name "w")))
  (bt:join-thread th))                                  ; → 3
(let ((lock (bt:make-lock)) (n 0))
  (bt:with-lock-held (lock) (incf n)) n)

(setq lparallel:*kernel* (lparallel:make-kernel 4))
(lparallel:pmapcar (lambda (x) (* x x)) '(1 2 3))       ; → (1 4 9)
(lparallel:force (lparallel:future (+ 1 2)))            ; → 3
(lparallel:plet ((a 1) (b 2)) (+ a b))                  ; → 3
(lparallel:end-kernel)
```

- `bordeaux-threads`（`bt`）: `make-thread join-thread thread-join current-thread thread-name thread-alive-p threadp all-threads thread-yield make-lock acquire-lock release-lock with-lock-held with-recursive-lock-held with-mutex`。
- `lparallel`: `*kernel* make-kernel end-kernel future force fulfilledp plet pand por pfuncall pmapcar pmapc preduce`。
- `lparallel.queue`: `make-queue push-queue pop-queue try-pop-queue peek-queue queue-count queue-empty-p queue-full-p`。
- 配列の `incf`（`(incf (aref v i))`）は、ロックの中で足す。

---

## 20. そのほかのパッケージ

- **uiop**: `getcwd chdir getenv run-program quit read-file-string write-file-string delete-file-if-exists ensure-all-directories-exist subpathname absolute-pathname-p relative-pathname-p file-exists-p directory-exists-p`。
  - `(uiop:subpathname "/opt/java25" "bin")` は、base をいつもディレクトリとして扱う（`/` がなくても `/opt/java25/bin`）。
  - `(uiop:run-program '("echo" "hi") :output :string)` → `"hi\n"`（`--allow-run` が要る）。戻り値は `(values 出力 エラー出力 終了コード)`。
    `:output` と `:error-output` は `nil`（捨てる。既定）・`t`（端末に出す）・`:string`・`:lines`（行のリスト）。`:error-output :output` で標準出力にまとめる。
    終了コードが 0 でなければエラー。`:ignore-error-status t` でエラーにしない。コマンドをリストでなく文字列で書くと `/bin/sh -c` で動く。
    `:directory "sub"` でそのフォルダで動かす（相対パスは `*default-pathname-defaults*` から。ないフォルダは file-error）。
- **alexandria**: `compose curry rcurry ensure-list flatten iota shuffle hash-table-keys hash-table-values if-let when-let when-let* with-gensyms with-unique-names`。
- **ext**（`shlisp-extensions`）: `str while test-file assert-true assert-false vec-to-list ->int ->long ->float ->double ->bigint ->java-bool ->lisp-bool attr log-info java-import exit quit` など。
  - `(ext:attr 'x)` はシンボルを読んだ位置（`{:file "stdin" :line 27 ...}`）。
  - `(log-info "hello ~a" 1)` はログに INFO で書く。
- **dexador**（`dex`）: `get post put patch delete`（HTTP。`--allow-net` が要る）。**cl-cookie**: `make-cookie-jar cookie-jar-cookies cookie-name cookie-value cookie-domain cookie-path`。

---

## 21. ない物と、代わりの書き方（AI が書いてしまいがちな物）

| 書きたい物 | 本lisp では |
|---|---|
| `(setf (car x) v)`・`rplaca`・`nconc`・`nreverse`・`delete` | 新しいリストを作る（`cons`・`append`・`reverse`・`remove`） |
| `(sort x ...)` の戻り値を捨てる | `(setq x (sort x ...))` |
| `floor`・`round`・`truncate`・`ceiling` | `java-math:floor`・`java-math:round`・`java-math:floor-div`・`java-math:ceil` |
| `sqrt`・`expt`・`exp`・`log` | `java-math:sqrt`・`java-math:pow`・`java-math:exp`・`java-math:log` |
| `random` | `java-math:random`（0 以上 1 未満の double） |
| `float` | `ext:->double`・`ext:->float` |
| `read-line` | `uiop:read-file-string` と `.lines`（7 章） |
| `with-open-file` の `:direction :output` | `uiop:write-file-string` |
| `defstruct`・`defclass`・`defgeneric`・`defmethod` | ない。plist や ハッシュテーブル（`{ }` や `make-hash-table`）を使う |
| `define-condition` | ない。`(error 'simple-error ...)` などとメッセージで区別 |
| `destructuring-bind` | `(loop for (a b) in ...)` か、`first`・`second` |
| `typecase`・`ecase` | `cond` と `integerp`・`stringp` など |
| `tagbody`・`go` | `loop`・`do`・`while`・`block` と `return-from` |
| `remove-duplicates`・`mapcan`・`assoc-if`・`getf` | ない。`loop` や `remove-if` で書く |
| `type-of`・`class-of`・`typep` | ない。`integerp` などの述語を使う |
| `equalp` | ない。`string-equal`（大文字・小文字を見ない比べ）など |
| `do-symbols`・`apropos` | ない |
| `position`・`find`・`count`・`remove` を文字列に使う | リストだけ。文字列は `search` か Java（`.indexOf`） |
| 文字列の split | Java（`.split` は配列、`.lines` は 7 章） |
| `#\Newline`・`#\Tab` | `(code-char 10)`・`(code-char 9)`、文字列なら `(format nil "~%")` |
| `~(`・`~$` の format | `string-downcase` / `string-upcase`、`~,2f` |
| `loop ... being the hash-keys` | `maphash`・`alexandria:hash-table-keys` |
| `(format nil "~A/x" (uiop:getcwd))` | `(merge-pathnames "x" (uiop:getcwd))` |

---

## 22. 開発中（変わることがある）

### 22-1. defsystem-alpha（ASDF に似たシステムの定義）

```lisp
;; my-app/my-app.asd
(defsystem-alpha:defsystem "my-app"
  :version "0.1.0"
  :description "..."
  :depends-on ("my-util")                                  ; ほかの Lisp のシステム（.asd を探す）
  :depends ("silver-haired-gson-0.4.0.jar"                 ; my-app/lib/ の jar（プラグイン）
            [:maven "com.google.code.gson" "gson" "2.10.1"])   ; Maven の jar
  :components ("util" (:file "main")))                     ; 拡張子がなければ .lisp。書いた順に読む

(load "my-app/my-app.asd")                 ; 登録するだけ（何も読まない）
(defsystem-alpha:load-system "my-app")     ; → t
(defsystem-alpha:find-system "my-app")     ; 登録した内容
(defsystem-alpha:registered-systems)
```

- `defsystem` は登録だけ。読むのは `load-system`。読んでいる間、`*default-pathname-defaults*` は .asd のフォルダ。
- `:depends-on` の .asd を探す順: 登録済み → 同じフォルダの `名前.asd` → 隣のフォルダの `../名前/名前.asd` → `defsystem-alpha:*central-registry*`（フォルダのリスト）。
- jar を読むには `--allow-ffi` が要る（Maven の jar も。例: `--allow-ffi=my-app,$HOME/.m2/repository`）。
- `[:maven ...]` は `~/.m2/repository` → `~/.shlisp3/repository` → ダウンロード（`--allow-net=repo.maven.apache.org`）の順に探す。依存する jar はたどらないので、要る jar は全部書く。
- 知らないキーワードはエラー。パッケージの名前は `asdf` にするかもしれない。
- `(defsystem-alpha:maven-download "group" "artifact" "version")` で jar だけを取ってくる。

### 22-2. defsystem-alpha:write-java-project

`:java (:module "..." :group "..." :plugin "..." :exports (...) :requires (...))` を書いた defsystem から、.asd のフォルダに `pom.xml` と `src/main/java/module-info.java` を作る（`--allow-read`・`--allow-write` が要る）。

### 22-3. コンパイラ

- `(compile 'f)` は関数を Java にコンパイルする（`(defun sq (x) (* x x)) (compile 'sq)` → `(sq 7)` は 49）。
- `(compile3-file "a.lisp" "出力フォルダ" "java.package")` は、ファイルを Java のソースにする。

### 22-4. プラグインを読む

- `(require '[io.github.shlisp.gson :as g])`・`(lazy-plugin ...)`・`(load-library ...)`。形がまだ決まっていない。defsystem-alpha の `:depends` を使う方がよい。

### 22-5. まだ一部だけの物

- パス: `merge-pathnames`・`pathname-name`・`pathname-type` まで。`make-pathname`・`namestring`・`directory` はこれから。
- `with-open-file` の書き込み・`read-line`。
- `ext:java-proxy`（Java のインターフェースを Lisp で実装する）。
- `position`・`find` などを文字列・ベクタに広げること。
