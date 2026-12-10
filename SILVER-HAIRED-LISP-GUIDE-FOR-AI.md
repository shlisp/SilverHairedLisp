# 本lisp（SILVER-HAIRED lisp）0.4.0 で Lisp を書く AI のための仕様

この文書は、本lisp の Lisp のコードを AI に書いてもらう時に、AI に読ませるための物です。
今の動き（AS-IS）を書いています。2026-12-09 に、公開した 0.4.0（`shlisp4/bin`）で動かして確かめました。

---

## 0. AI へのお願い（まずここを守る）

本lisp は Common Lisp（CL）に近いですが、**CL と違う所がたくさんあります**。CL の知識だけで書くと動きません。

1. **cons は書き換えられない。** `(setf (car x) ...)`・`(setf (cdr x) ...)`・`rplaca`・`nconc`・`nreverse` などは使わない。新しいリストを作って返す。
2. **偽は `nil` と Java の `null`（表示は `%null`）だけ。** `0`・`""`・空のベクタ `[]`・Java の `Boolean.FALSE` は真。
3. **シンボルは大文字・小文字を区別する。** `'Foo` と `'foo` は別のシンボル。読む時に大文字にしない。表示も書いたとおり。（パッケージ名とクラス名は区別しない。16・17 章）
4. **数は Java の決まり。** `(/ 7 2)` は `3`（整数の割り算）。int があふれると回る（`(+ 2147483647 1)` → `-2147483648`）。分数や複素数は別のパッケージ。
5. **CL の標準関数でも、ない物が多い。** 使う前に 3 章の一覧を見る。ない物は 21 章の代わりの書き方を使う。
6. **ファイル・ネット・環境変数・外のプログラム・多くの Java のクラスには、起動の時の許可が要る**（18 章）。
7. **Java の呼び出しは最小限にする**（17 章）。Lisp の関数で書ける物は Lisp で書く。
8. `declare` の型は、コンパイルした時だけ効く（23 章）。
9. 開発中の機能（22 章）は、変わることがある。

---

## 1. 起動・読み込み・テスト

```
./shlm.sh                      対話（REPL）。プロンプトは  cl-user >>
./shlm.sh file.lisp            file.lisp を load してから REPL
./shlm.sh -A                   全部を許可して起動（開発とテスト用。18 章）
```

- REPL は、値を表示した次の行に、その値の Java のクラスを表示する（例: `3` の次に `java.lang.Integer`）。
- `(load "a.lisp")` でファイルを読む。相対パスは `*default-pathname-defaults*`（起動したフォルダ）から。
- `(exit)`・`(quit)`（どちらも ext）か `(uiop:quit)` で終わる。

### テスト

```lisp
;; test.txt
(assert-true "add-1" (= (+ 1 2) 3))
(assert-true "str-1" (equal (string-upcase "ab") "AB"))
(assert-false "not-1" (null 1))

;; REPL で
(test-file "test.txt")   ; → {:test-success 3 :test-fail nil :test-debugger nil}
```

- `assert-true` と `assert-false` は、1 つ目に名前（文字列）、2 つ目に式を書く。
- 失敗した物は名前のリストになる（`:test-fail ("add-1")`）。
- 起動したフォルダの外のファイルを `test-file`・`load` するには `--allow-read` が要る。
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
| `t`、`0`、`""`、`[]`、`#()`、Java の `Boolean.FALSE`（表示は `%false`）など、ほかの全部 | 真 |

- Java のメソッドが `boolean` を返すと、`t` か `nil` になる（`(.isEmpty list)` → `nil`）。なので `if` でそのまま使える。
- Lisp の真偽を Java の `Boolean` にするのは `(ext:->java-bool x)`（→ `%true` か `%false`）。逆は `ext:->lisp-bool`。
- `%false` のオブジェクトは**真**として扱われる（`(if (->java-bool nil) 'a 'b)` → `a`）。Java の Boolean を条件に使う時は `->lisp-bool` で直す。
- JSON の `true`・`false`・`null` も `%true`・`%false`・`%null` になる（20 章）。

---

## 3. 使える物の一覧（common-lisp パッケージ）

ここにない CL の関数・マクロは、**ない**と考える。

**特殊形式・マクロ**

`quote function backquote（` , ,@） lambda if progn prog1 prog2 when unless cond case（otherwise） and or
let let* setq setf incf decf push pop flet labels block return return-from catch throw unwind-protect
defun defmacro defvar defparameter defconstant declare declaim the eval-when
do do* dolist dotimes loop multiple-value-bind multiple-value-call multiple-value-list multiple-value-prog1 nth-value
handler-case handler-bind restart-case with-simple-restart ignore-errors
defpackage in-package do-symbols do-external-symbols with-open-file with-output-to-string`

本lisp だけの物（`ext` パッケージ。cl-user ではそのまま書ける）: `while`（`(while 条件 本体...)`）、`new`（Java。17 章）、`assert-true`・`assert-false`（1 章）。

**名前はあるが使えない特殊形式**（書くと `special operator not supported yet` のエラー）: `tagbody go macrolet symbol-macrolet progv locally load-time-value`。

**関数**

- リスト: `car cdr`（`caar`〜`cddddr`）`cons list list* append copy-list copy-tree first`〜`tenth rest last（2 引数も） butlast nth nthcdr endp length reverse member member-if assoc rassoc find find-if position position-if count count-if remove remove-if remove-if-not subst subst-if union intersection set-difference subsetp mapcar mapc reduce every some sort stable-sort coerce`
- 述語: `not atom consp listp null symbolp keywordp stringp characterp numberp integerp floatp rationalp complexp functionp hash-table-p arrayp vectorp simple-vector-p packagep pathnamep streamp output-stream-p boundp fboundp constantp special-operator-p eq eql equal equalp`
- 数: `+ - * / = /= < > <= >= 1+ 1- abs max min mod rem evenp oddp zerop plusp minusp floor ceiling truncate round expt gcd lcm ash logand logior logxor lognot logeqv logtest logbitp logcount integer-length numerator denominator realpart imagpart complex conjugate`、定数 `pi`
- 文字: `char char-code code-char char-upcase char-downcase char-equal char= char/= char< char> char<= char>= alpha-char-p alphanumericp upper-case-p lower-case-p digit-char-p digit-char`
- 文字列: `string string= string/= string< string> string<= string>= string-equal string-lessp string-greaterp string-not-equal string-not-greaterp string-not-lessp string-upcase string-downcase string-capitalize string-trim string-left-trim string-right-trim subseq concatenate elt search parse-integer schar`
- 配列: `make-array vector aref svref row-major-aref array-dimension array-dimensions array-rank array-total-size array-in-bounds-p array-row-major-index`
- ハッシュ: `make-hash-table gethash remhash clrhash maphash hash-table-count`
- 関数・評価: `apply funcall eval compile macroexpand macroexpand-1 macro-function symbol-function symbol-value makunbound values values-list gensym`
- シンボル・パッケージ: `symbol-name symbol-package intern find-symbol export import shadow shadowing-import use-package make-package find-package package-name package-nicknames package-use-list package-shadowing-symbols list-all-packages`
- 出力: `print prin1 princ terpri fresh-line write-string write-line write-char format prin1-to-string princ-to-string finish-output force-output make-string-output-stream get-output-stream-string`
- 読む: `read read-from-string read-line read-char peek-char unread-char open close load`
- コンディション: `error cerror warn signal invoke-debugger break abort continue muffle-warning store-value use-value invoke-restart invoke-restart-interactively compute-restarts find-restart restart-name`
- ファイル・パス: `probe-file pathname merge-pathnames namestring pathname-name pathname-type`
- そのほか: `describe sleep get-internal-real-time lisp-implementation-type lisp-implementation-version`

**変数**: `*package* *standard-output* *default-pathname-defaults* *load-pathname* *load-truename* *gensym-counter* *print-level*`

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
- `floor ceiling truncate round` は CL と同じく 2 つの値を返す（`(floor 7 2)` → `3` と `1`）。`round` は .5 を偶数の方へ丸める（`(round 2.5)` → `2`、`(round 3.5)` → `4`）。
- `expt` は整数どうしだとあふれて回る（`(expt 2 100)` → `0`）。大きい数は `java-bigint` を使う。`(expt 2 0.5)` → `1.4142135623730951d0`。
- `(coerce 1 'float)` は **double**（`1.0d0`）になる。
- **CL の `sqrt exp log float random` は common-lisp にない。** `math` パッケージ（Java の `Math`）を使う:

```lisp
(math:sqrt 2)          ; → 1.4142135623730951d0
(math:pow 2 10)        ; → 1024.0d0
(math:floor 7.5)       ; → 7.0d0（double のまま。整数がほしい時は cl の floor）
(math:floor-div 7 2)   ; → 3
(math:floor-mod -7 2)  ; → 1
(math:random)          ; → 0 以上 1 未満の double
(math:round 2.5)       ; → 3（Java の Math.round。cl の round とは違う）
math:PI                ; → 3.141592653589793d0（cl の pi と同じ）
```

  `math` の関数: `abs acos asin atan atan2 cbrt ceil copy-sign cos cosh exp expm1 floor floor-div floor-mod hypot log log10 log1p pow random rint round signum sin sinh sqrt tan tanh to-degrees to-radians` など（Java の `Math` と同じ名前をハイフンでつないだ物）と、定数 `PI`・`E`。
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

- `:key`・`:test` が使える（`(sort l #'< :key #'second)`、`(assoc "b" al :test #'equal)`、`(find 2 l :key #'first)`）。

---

## 7. 文字と文字列

- 文字列は Java の `String`（変更できない）。文字は `#\a`。
- 文字の名前は CL で決まっている物が使える: `#\Space #\Newline #\Tab #\Return #\Page #\Rubout #\Backspace`（大文字・小文字どちらでも読める）。
- 名前のない文字は `(code-char 9)` のように書く（数は Unicode のコードポイント）。
- `(char "abc" 1)` → `#\b`、`(subseq "hello" 1 3)` → `"el"`、`(concatenate 'string "a" "b")` → `"ab"`、`(reverse "abc")` → `"cba"`。
- 位置は Java の char の位置（UTF-16）。
- `(search "ab" "xxabyab")` → `2`（文字列・リスト・ベクタに使える）。
- **`position`・`find`・`count`・`remove` はリストだけ。** 文字列とベクタには使えない（エラー）。文字列は `search` を使う。
- 文字列をつなぐのに便利な `(ext:str "a" 1 :k)` → `"a1:k"`（`princ` した形をつなぐ）。
- Java のメソッドも使える: `(.length "abc")` → `3`、`(.toUpperCase "abc")`、`(.substring "hello" 1 3)`、`(.contains "abc" "b")` → `t`。
- **分割（split）の関数はない。** `search` と `subseq` で書く（許可が要らない）:

```lisp
(defun split (str sep)
  (let ((p (search sep str)))
    (if p
        (cons (subseq str 0 p) (split (subseq str (+ p (length sep))) sep))
        (list str))))
(split "a,b,,c" ",")   ; → ("a" "b" "" "c")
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
- 配列（`#( )`）には `length`・`aref`・`subseq`・`reverse`・`(coerce v 'list)` が使える。`loop for x across` はベクタと文字列に使える。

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
- `alexandria:hash-table-keys`・`alexandria:hash-table-values`・`alexandria:hash-table-alist`・`alexandria:ensure-gethash` が使える。
- `loop ... being the hash-keys of` は**使えない**。`maphash` か `alexandria:hash-table-keys` を使う。

---

## 10. 変数・関数・マクロ

- `defun`・`lambda` の引数: `&optional`（既定値を書ける）・`&rest`・`&key`（既定値を書ける）・`&body`・`&aux`。

```lisp
(funcall (lambda (a &optional (b 10) &rest r) (list a b r)) 1)   ; → (1 10 nil)
(funcall (lambda (&key (a 1) b) (list a b)) :b 2)                ; → (1 2)
```

- `defvar`・`defparameter` はスペシャル変数（動的な束縛）。`let` で束縛し直すと、呼んだ関数からも見える。
- **ローカルな `(declare (special x))` は効かない**（23 章）。動的な変数は `defvar`・`defparameter` で作る。
- `defconstant` で定数を作れる（`let` や引数で束縛するとエラー）。
- `defmacro` とバッククォート（`` ` `` `,` `,@`）が使える。
- `flet`・`labels`（再帰できる）が使える。`macrolet` はない。
- `(compile 'f)` で関数を Java にコンパイルできる（22・23 章）。
- `(defun car ...)` のように **common-lisp の関数を定義し直すとエラー**（`package-error`。自分のパッケージで `:shadow` する）。

---

## 11. 制御

使える: `if when unless cond case`（`otherwise` も）`and or progn prog1 prog2 block return return-from catch throw unwind-protect do do* dolist dotimes while`。

**ない物**: `tagbody`・`go`・`prog`・`typecase`・`etypecase`・`ecase`・`ccase`・`destructuring-bind`・`psetq`・`rotatef`・`shiftf`。

- `dolist`・`dotimes` の 3 つ目（結果）を書ける: `(dotimes (i 3 'end) ...)`。
- キーワードのない `(loop 本体...)` は、`return` するまで終わりなく繰り返す。回数は `dotimes` か `(loop repeat 3 ...)`。

```lisp
(let ((i 0)) (loop (setq i (+ i 1)) (when (= i 3) (return i))))   ; → 3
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

**使えない**: `~(` `~)`（大文字・小文字の変換）、`~$`、`~w`、`~@r`（ローマ数字にならない）。エラーにならず、そのまま文字が出るので気をつける。

- `(format nil ...)` は文字列を返す。`(format t ...)` は標準出力に書く。
- double は `~a` で `1.5d0` と表示される。`d0` を出したくない時は `~f` か `~,2f`。

---

## 14. 入出力とファイル

- 出力: `print prin1 princ terpri fresh-line write-string write-line write-char format`。
- ファイルを読む・書く（`--allow-read`・`--allow-write` が要る。18 章）:

```lisp
(with-open-file (s "data/in.txt")                         ; 1 行ずつ読む
  (loop for line = (read-line s nil nil) while line collect line))
(with-open-file (s "out/a.txt" :direction :output :if-exists :supersede)
  (format s "l1~%")
  (write-line "l2" s))
(uiop:read-file-string "data/in.txt")            ; 全部を文字列で
(uiop:write-file-string "out/a.txt" "abc")       ; 上書き
```

- `read-line`・`read-char`・`peek-char`・`unread-char`・`read`（Lisp の式）が使える。`(read-line s nil :eof)` でファイルの終わりにエラーにしない。
- `open`・`close` もある。なるべく `with-open-file` を使う。
- 文字列に書く: `(with-output-to-string (s) (format s "hi ~a" 1))`。
- 文字列から読むストリーム（`with-input-from-string`・`make-string-input-stream`）はない。`read-from-string` を使う。
- パス:
  - `(merge-pathnames "util.lisp" *load-truename*)` → 今読んでいるファイルと同じフォルダの util.lisp。
  - **最後の `/` で意味が変わる**（CL と同じ）。`#P"/opt/java25/"` はディレクトリ、`#P"/opt/java25"` は /opt/ のファイル java25。
  - `(uiop:getcwd)` と `*default-pathname-defaults*` は `/` で終わる。`(format nil "~A/x" (uiop:getcwd))` のように `/` を足さない。`(merge-pathnames "x" (uiop:getcwd))` か `(uiop:subpathname (uiop:getcwd) "x")` を使う。
  - `pathname-name`・`pathname-type`: `"foo.tar.gz"` は名前 `"foo.tar"`・型 `"gz"`、`".emacs"` は名前 `".emacs"`・型 nil。
  - `(pathname "/a/b.c")` → `#P"/a/b.c"`、`(namestring #P"/a/b.c")` → `"/a/b.c"`。
  - `probe-file`・`uiop:file-exists-p`・`uiop:directory-exists-p` は、あれば本当の名前、なければ nil（`--allow-read` が要る）。
  - `make-pathname`・`directory`・`pathname-directory` は**ない**。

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
  (:use :cl :ext)          ; :ext も入れる（20 章）
  (:export #:hello))
(in-package :my-app)
(defun hello () "hi")
(defun helper () 1)
(in-package :cl-user)
(my-app:hello)     ; → "hi"
(my-app::helper)   ; export していない物は ::
```

- `defpackage` のオプション: `:use :export :nicknames :local-nicknames :shadow :shadowing-import-from :import-from :documentation :size`。
- **パッケージ名は大文字・小文字を区別しない**（`:my-app` と `"MY-APP"` は同じ）。シンボルの名前は区別する（5 章）。
- export していない物を `pkg:name` と書くと、**読む時にエラー**（`reader-error: The symbol f2 is not external in package foo (write foo::f2)`）。
- シンボルのパッケージは**読む時に決まる**。cl-user で `car` と書けば common-lisp の car。
- `do-symbols`・`do-external-symbols` でパッケージのシンボルを回れる。
- `ext` に自分で関数を足して export することはできない（`ext:my-ext` は読む時にエラー）。
- パッケージ名は、`java-import` したクラスの名前とぶつけられない（17 章）。

---

## 17. Java を使う

### 17-1. 考え方

- Clojure は Java の呼び出し（Java interop）をたくさん使って Lisp を書く文化。
- 本lisp は、制限のない Java の呼び出しは脆弱性の元になると考えている。**Java の呼び出しは最小限にする文化**。Lisp の関数（3 章）や、20 章のパッケージで書ける物はそちらを使う。

### 17-2. 書き方

```lisp
(new ArrayList)                       ; インスタンスを作る
(let ((l (new ArrayList)))
  (.add l 1) (.add l "a")
  (list (.size l) (.isEmpty l) l))              ; → (2 nil [1 "a"])

(let ((sb (new StringBuilder)))
  (.append sb "a") (.append sb 1) (.toString sb))   ; → "a1"

(.getYear (LocalDate:of 2026 11 27))            ; → 2026
(Math:abs -5)                                   ; → 5
Math:PI                                         ; static のフィールド → 3.141592653589793d0
```

- インスタンスのメソッドは `(.メソッド オブジェクト 引数...)`。
- static メソッドは `(クラス:メソッド 引数...)`、static のフィールドは `クラス:名前`。クラスは 17-3 の物か、`java-import` した物。完全な名前（`java.lang.Math:PI`）でも書ける。Clojure の `Math/PI` の書き方はない。
- Java の値はラップしない。`String`・`Integer`・`Long`・`Double`・`Boolean`・`BigDecimal`・`BigInteger`・`java.time` の日付・`UUID` は、そのまま Lisp の値。
- `boolean` を返すメソッドは `t` / `nil` になる。`null` は `%null`（偽）。
- 可変長引数のメソッド（`Arrays:asList` など）は、そのままでは呼べない。
- **オーバーロード**: 同じ名前で引数の型だけが違うメソッドは、今はインタプリタとコンパイラで選ばれる物が違うことがある。そういうメソッドは使わない（トラブルの元）。

### 17-3. 起動しただけで使えるクラス

`java-import` なしで、短い名前で使える:

```
java.lang:  String StringBuilder CharSequence Integer Long Short Byte Double Float Number
            Boolean Character Math Comparable Iterable
java.math:  BigInteger BigDecimal
java.time:  LocalDate LocalDateTime LocalTime Instant OffsetDateTime Duration
java.util:  UUID Optional（返ってきた物を使うため。Lisp で作る用ではない）
            Collection List Set Map Map$Entry Iterator ArrayList HashMap LinkedHashMap HashSet LinkedHashSet
```

- これ以外のクラスは、既定では使えない（JavaGuard。`access-denied`）。メソッドが返したオブジェクトのクラスも同じ（例: `(.lines "a")` が返す Stream の `.toList` は、既定では `access-denied`）。
- クラスを足すのは起動の時の `--allow-java=java.util.Random,java.util.TreeMap`（`-A` なら全部）。足したクラスは `(java-import '[java.util Random TreeMap])` してから使う。
- Java の配列（例: `(.split "a,b" ",")`）は、`ext:vec-to-list` ではリストにできない。`--allow-java=java.util.Arrays`（か `-A`）で起動して、`(java-import '[java.util Arrays])` してから `(ext:vec-to-list (.toList (Arrays:stream (.split "a,b" ","))))` → `("a" "b")`。文字列の分割なら 7 章の `split` の方がよい。

### 17-4. パッケージ名とクラス名

- `cl:car` のように書いた時の `:` の左は、パッケージ名のことも、Java のクラス名のこともある。どちらも大文字・小文字を区別しない。
- なので、同じ名前のパッケージとクラスは作れない:
  - `(java-import '[java.util Collections])` の後で `(defpackage collections ...)` → エラー（`package name collections is already used by the Java class java.util.Collections`）。
  - `(defpackage :treemap ...)` の後で `(java-import '[java.util TreeMap])` → エラー（`TreeMap is already a package name`）。

### 17-5. -A（--allow-all）でも使えない物（脆弱性の予防）

- `(.getClass x)` は、既定では呼べない（`-A` の時だけ呼べる）。
- 触れないクラス（`-A` でも）: `java.lang.System` `java.lang.Runtime` `java.lang.Thread` `java.lang.ThreadGroup`。
  `System` の代わりは `system` パッケージ（20 章）。スレッドは `bt`（19 章）。
- `java-import` できないパッケージ（`-A` でも）:

```
java.lang.reflect.  java.lang.invoke.  java.lang.foreign.（FFM。C の関数・メモリ）
java.lang.instrument.  java.nio.file.  java.nio.channels.  java.net.  java.security.
java.beans.（XMLDecoder など）  java.sql.（DriverManager でネットにつながる）  java.util.prefs.
java.awt.  javax.swing.  javax.naming.（JNDI）  javax.script.  javax.tools.  javax.management.
javax.sound.  java.rmi.  jdk.jshell.  jdk.internal.  sun.  io.github.shlisp.
```

  ファイル・ネットは、Java でなく 14・20 章の関数（`uiop`・`dexador`）と 18 章の許可を使う。

---

## 18. 許可（起動の引数。deno と同じ考え方）

何も書かないで起動すると、危ない所に触れない。触ると `access-denied`。

```
--allow-read[=data,/tmp/in]      ファイルを読む（with-open-file・uiop:read-file-string・probe-file など）
--allow-write[=out]              ファイルを書く・消す（with-open-file の :direction :output・uiop:write-file-string など）
--allow-env[=HOME,LANG]          環境変数（uiop:getenv）
--allow-run[=ls,/usr/bin/jq]     外のプログラム（uiop:run-program）
--allow-net[=example.com,localhost:8080,*.example.com]   ネット（dexador など）
--allow-ffi[=lib,/opt/jars]      jar を読む（22 章の asdf の :depends）
--allow-java=CLASS,...           Java のクラス（17 章）
-A / --allow-all                 全部（17-5 の物は除く）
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

### 20-1. 起動した時にあるパッケージ

本lisp では quickload は使えない。次のパッケージは、起動した時から入っている（ダウンロードしなくてよい）。

| パッケージ | 別名 | 何か |
|---|---|---|
| `common-lisp` | `cl` | 3 章 |
| `cl-user` | `user` | REPL のパッケージ |
| `keyword` | | キーワード |
| `shlisp-extensions` | `ext` | 本lisp だけの物 |
| `system` | | `System` の代わり |
| `uiop` | | ファイル・環境変数・外のプログラム |
| `alexandria` | | 便利な関数・マクロ |
| `asdf`・`asdf-user` | | システムの定義（22 章） |
| `bordeaux-threads` | `bt` | スレッド（19 章） |
| `lparallel`・`lparallel.queue` | | 並列（19 章） |
| `math` | | Java の `Math`（4 章） |
| `java-bigint`・`ratio`・`complex` | | 大きい整数・分数・複素数（4 章） |
| `json` | | JSON |
| `local-time` | | 日付と時刻 |
| `dexador` | `dex` | HTTP |
| `cl-cookie` | | クッキー |

- パッケージ名は大文字と小文字を区別しない。

### 20-2. cl-user と、自分のパッケージ

- cl-user は `(defpackage cl-user (:use :cl :ext))` のように作られている。なので `cl` と `ext` のシンボルは修飾なしで使える。ほかのパッケージのシンボルは `uiop:getcwd` のように修飾する。
- 本lisp は、ext の関数（`str`・`while`・`test-file` など）がないと困ることが多い。**自分のパッケージを作る時は、`:ext` も `:use` する**。`:ext` を省かない。
- alexandria はふつう修飾しないで使うので、使う時は `:use` に入れる:

```lisp
(defpackage :my-app
  (:use :cl :ext :alexandria))
```

- REPL を終わる `quit`・`exit` は CL にないので、ext にある（`(ext:quit)`・`(ext:exit)`）。

### 20-3. 各パッケージの関数

- **ext**（`shlisp-extensions`）: `str while new test-file assert-true assert-false vec-to-list ->int ->long ->float ->double ->bigint ->java-bool ->lisp-bool attr log-info java-import java-imported-classes java-type compile3-file exit quit` など。
  - `(ext:attr 'x)` はシンボルを読んだ位置（`{:file "stdin" :line 27 ...}`）。
  - `(log-info "hello ~a" 1)` はログに INFO で書く。
- **uiop**: `getcwd chdir getenv run-program quit read-file-string write-file-string delete-file-if-exists ensure-all-directories-exist subpathname absolute-pathname-p relative-pathname-p file-exists-p directory-exists-p`。
  - `(uiop:subpathname "/opt/java25" "bin")` は、base をいつもディレクトリとして扱う（`/` がなくても `/opt/java25/bin`）。
  - `(uiop:run-program '("echo" "hi") :output :string)` → `"hi\n"`（`--allow-run` が要る）。戻り値は `(values 出力 エラー出力 終了コード)`。
    `:output` と `:error-output` は `nil`（捨てる。既定）・`t`（端末に出す）・`:string`・`:lines`（行のリスト）。`:error-output :output` で標準出力にまとめる。
    終了コードが 0 でなければエラー。`:ignore-error-status t` でエラーにしない。コマンドをリストでなく文字列で書くと `/bin/sh -c` で動く。
    `:directory "sub"` でそのフォルダで動かす（相対パスは `*default-pathname-defaults*` から。ないフォルダは file-error）。
- **alexandria**: `compose curry rcurry ensure-list flatten iota shuffle random-elt clamp lerp mean median mappend hash-table-keys hash-table-values hash-table-alist ensure-gethash starts-with-subseq ends-with-subseq format-symbol symbolicate parse-body if-let when-let when-let* with-gensyms with-unique-names once-only switch named-lambda define-constant`。
- **system**: `current-time-millis nano-time available-processors free-memory total-memory max-memory gc identity-hash-code line-separator property`。
  - `(system:property "os.name")`。読めるのは `os.name os.arch os.version java.version java.vendor java.vm.name java.vm.version java.specification.version file.separator path.separator line.separator` だけ（`user.home` などは `access-denied`）。
- **json**: `json-parse json-stringify json-pp`。
  - `(json:json-parse "{\"a\": [1, 2.5, true, null]}")` → `{"a" [1 2.5d0 %true %null]}`（オブジェクトは Map、配列は `[ ]`）。`(gethash "a" m)` で引く。
  - `(json:json-stringify {:a 1 :b [1 2]})` → `"{\"a\":1,\"b\":[1,2]}"`。`json-pp` は字下げして文字列にする。
- **local-time**: `now today parse-timestring format-timestring format-rfc3339-timestring timestamp+ timestamp- timestamp< timestamp= timestamp-year timestamp-month timestamp-day timestamp-hour timestamp-minute timestamp-second timestamp-difference timestamp-to-local-date` など。
  - `(local-time:format-timestring nil (local-time:now))` → `"2026-12-09T20:24:05.592882+09:00"`。
- **dexador**（`dex`）: `get post put patch delete`（HTTP。`--allow-net` が要る）。**cl-cookie**: `make-cookie-jar cookie-jar-cookies cookie-name cookie-value cookie-domain cookie-path`。

---

## 21. ない物と、代わりの書き方（AI が書いてしまいがちな物）

| 書きたい物 | 本lisp では |
|---|---|
| `(setf (car x) v)`・`rplaca`・`nconc`・`nreverse`・`delete` | 新しいリストを作る（`cons`・`append`・`reverse`・`remove`） |
| `(sort x ...)` の戻り値を捨てる | `(setq x (sort x ...))` |
| `sqrt`・`exp`・`log` | `math:sqrt`・`math:exp`・`math:log`（`expt` は cl にある） |
| `random` | `math:random`（0 以上 1 未満の double）。整数なら `(floor (* (math:random) n))` |
| `float` | `ext:->double`・`ext:->float`・`(coerce x 'float)`（double になる） |
| `defstruct`・`defclass`・`defgeneric`・`defmethod` | ない。plist や ハッシュテーブル（`{ }` や `make-hash-table`）を使う |
| `define-condition` | ない。`(error 'simple-error ...)` などとメッセージで区別 |
| `destructuring-bind` | `(loop for (a b) in ...)` か、`first`・`second` |
| `typecase`・`ecase` | `cond` と `integerp`・`stringp` など |
| `tagbody`・`go`・`prog` | `loop`・`do`・`while`・`block` と `return-from` |
| `psetq`・`rotatef` | `let` で一度受けてから `setq` |
| `macrolet`・`symbol-macrolet` | `defmacro` |
| `remove-duplicates`・`mapcan`・`assoc-if`・`getf` | ない。`loop` や `remove-if`、`alexandria:mappend` で書く |
| `type-of`・`class-of`・`typep` | ない。`integerp` などの述語を使う |
| `position`・`find`・`count`・`remove` を文字列・ベクタに使う | リストだけ。文字列は `search`、ベクタは `(coerce v 'list)` してから |
| 文字列の split | 7 章の `split`（`search` と `subseq`） |
| `with-input-from-string` | `read-from-string` |
| `make-pathname`・`directory` | `merge-pathnames`・`uiop:subpathname` |
| `~(`・`~$` の format | `string-downcase` / `string-upcase`、`~,2f` |
| `loop ... being the hash-keys` | `maphash`・`alexandria:hash-table-keys` |
| `(format nil "~A/x" (uiop:getcwd))` | `(merge-pathnames "x" (uiop:getcwd))` |
| ローカルな `(declare (special x))` | `defvar`・`defparameter` |
| `java.lang.System`（時刻・プロパティ） | `system` パッケージ（20 章） |

---

## 22. 開発中（変わることがある）

### 22-1. asdf（ASDF に似たシステムの定義）

- .asd のファイルは `asdf-user` パッケージで読む（`load` が .asd の時だけ）。.asd の中では `asdf:` を書かずに `(defsystem ...)` と書ける。ファイルの外（REPL など）では `asdf:defsystem` と書く。

```lisp
;; my-app/my-app.asd
(asdf:defsystem "my-app"
  :version "0.1.0"
  :description "..."
  :depends-on ("my-util")                                  ; ほかの Lisp のシステム（.asd を探す）
  :depends ("silver-haired-gson-0.4.0.jar"                 ; my-app/lib/ の jar（プラグイン）
            [:maven "com.google.code.gson" "gson" "2.10.1"])   ; Maven の jar
  :components ("util" (:file "main")))                     ; 拡張子がなければ .lisp。書いた順に読む

(load "my-app/my-app.asd")                 ; 登録するだけ（何も読まない）
(asdf:load-system "my-app")     ; → t
(asdf:find-system "my-app")     ; 登録した内容
(asdf:registered-systems)
```

- `defsystem` は登録だけ。読むのは `load-system`。読んでいる間、`*default-pathname-defaults*` は .asd のフォルダ。
- `:depends-on` の .asd を探す順: 登録済み → 同じフォルダの `名前.asd` → 隣のフォルダの `../名前/名前.asd` → `asdf:*central-registry*`（フォルダのリスト）。
- jar を読むには `--allow-ffi` が要る（Maven の jar も。例: `--allow-ffi=my-app,$HOME/.m2/repository`）。
- `[:maven ...]` は `~/.m2/repository` → `asdf:*maven-local-repository*`（既定は `~/.shlisp3/repository`）→ ダウンロード（`--allow-net=repo.maven.apache.org`）の順に探す。依存する jar はたどらないので、要る jar は全部書く。
- 知らないキーワードはエラー。
- `(asdf:maven-download "group" "artifact" "version")` で jar だけを取ってくる。

### 22-2. asdf:write-java-project

`:java (:module "..." :group "..." :plugin "..." :exports (...) :requires (...))` を書いた defsystem から、.asd のフォルダに `pom.xml` と `src/main/java/module-info.java` を作る（`--allow-read`・`--allow-write` が要る）。

### 22-3. コンパイラ（compiler3）

- `(compile 'f)` は関数を Java にコンパイルする（`(defun sq (x) (* x x)) (compile 'sq)` → `(sq 7)` は 49）。
- `(compile3-file "a.lisp" "出力フォルダ" "java.package")` は、ファイルを Java のソースにする。
- コンパイルできない書き方があると、メッセージ（`compiler3: ...`）を出して、関数はインタプリタのまま動く。
- 速くする書き方は 23 章（`declare`）。

### 22-4. プラグインを読む

- `(lazy-plugin ...)`・`(load-library ...)`。形がまだ決まっていない。asdf の `:depends` を使う方がよい。

### 22-5. まだ一部だけの物

- パス: `pathname`・`merge-pathnames`・`namestring`・`pathname-name`・`pathname-type` まで。`make-pathname`・`directory`・`pathname-directory` はこれから。
- `ext:java-proxy`（Java のインターフェースを Lisp で実装する）。
- `position`・`find` などを文字列・ベクタに広げること。
- `(coerce x 'float)` などの数の変え方（0.5.0 で見直す）。

---

## 23. declare と型（compiler3 だけが読む）

`declare` は、変数の型などを書いておく物。

- **インタプリタは declare を読まない**（`(declare ...)` は何もしない）。型が違う値を渡してもエラーにならない。
- **compiler3**（`(compile 'f)` と `compile3-file`）が読んで、速い Java にする。型が違う値を渡すと、呼んだ時にエラーになる。
- なので、インタプリタとコンパイルした物で答えが変わることがある。型を書く時は、型どおりの値を渡す。

### 23-1. 数の型（`java-type`）

```lisp
(defun add (a b)
  (declare (java-type int a b))
  (+ a b))
(compile 'add)
(add 2147483647 1)   ; → -2147483648（int があふれて回る。Java と同じ）
```

| 書き方 | Java の型 |
|---|---|
| `(declare (java-type int a b))` | `int`（32 ビット。あふれたら回る） |
| `(declare (java-type long a b))` | `long`（64 ビット。あふれたら回る） |
| `(declare (java-type double x))` | `double`（`1.5d0` など） |

- 書ける名前は **int・long・double の 3 つだけ**。`float` は書けない（`class not found: float` と言ってコンパイルしない）。
- 1 つの宣言に変数をいくつも並べられる（`(java-type int a b c)`）。
- 大きい数を使う時は long にする（`(* 100000 100000)` は int だと `1410065408` に回る）。

### 23-2. CL の型の名前

CL の書き方でも書けるが Java の型で書いた方が良い

| 書き方 | Java の型 |
|---|---|
| `(declare (fixnum n))`・`(declare (type fixnum n))` | `long` |
| `integer`・`bit`・`(integer 0 100)`・`(signed-byte 32)`・`(unsigned-byte 8)`・`(mod 10)` | `long` |
| `int` | `int` |
| `long` | `long` |
| `double`・`double-float`・`long-float` | `double` |
| ほか（`single-float`・`float`・`real`・`number`・`string`・`list` など） | 見ない（普通の Lisp の値のまま） |

- **fixnum は long**（CL の fixnum より広い）。
- `(integer 0 100)` のような範囲は確かめない。long として扱うだけ。

### 23-3. Java のクラスの型ヒント

```lisp
(defun f (sb)
  (declare (java-type StringBuilder sb))
  (.append sb "x")
  (.toString sb))
```

- `(.append sb ...)` が、リフレクションでなく直接の呼び出しになる（速い）。
- クラスは、17-3 の短い名前か、`java-import` した物か、完全な名前（`java.lang.StringBuilder`）。許可のないクラスは書けない。

### 23-4. ハッシュテーブル

```lisp
(defun get1 (h) (declare (java-type (hash-table long) h)) (gethash 1 h))
(get1 (make-hash-table :key-type 'long))
```

- `hash-table`・`(hash-table long)`・`(hash-table int)` が書ける。キーの型だけで、値の型は書けない。
- `(hash-table long)` と書いた時は、`(make-hash-table :key-type 'long)` で作った表を渡す。普通の `(make-hash-table)` を渡すとエラー（`not a hash-table with :key-type long`）。

### 23-5. 書ける場所

`declare` は、次のフォームの**本体の先頭**に書く: `defun`（引数）・`let`・`let*`・`lambda`・`dotimes`・`dolist`・`do`・`do*`。

```lisp
(defun sum-to (n)
  (let ((s 0))
    (declare (java-type long s))
    (dotimes (i n) (setq s (+ s i)))
    s))
```

- **`&optional`・`&rest`・`&key` がある関数の引数には、型を書けない**（`java-type with &optional / &rest / &key is not supported yet` と言ってコンパイルしない）。

### 23-6. 型と違う値を渡した時

| | インタプリタ | コンパイルした関数 |
|---|---|---|
| int に `1.5` | 見ない（`(+ 1.5 2)` を計算して 3.5） | エラー `not an int: 1.5d0` |
| int に `3000000000`（long） | 見ない | エラー `not an int: 3000000000` |
| double に `3`（int） | 見ない | エラー `not a double: 3`（`3.0d0` と書く） |
| long（fixnum）に `5`（int） | 見ない | よい（int は long にする） |

### 23-7. declare 以外の型の書き方

```lisp
(defun g (a) (the int (+ a 1)))                        ; 式の型
(declaim (ftype (function (int int) int) add2))        ; 関数の引数と戻り値の型を、関数の外に書く
(defun add2 (a b) (+ a b))
(declaim (java-type StringBuilder *sb*))               ; スペシャル変数のクラスの型ヒント
```

- `the`・`ftype` の型の名前は 23-1・23-2 と同じ。インタプリタは見ない。

### 23-8. 書いても何もしない宣言

次は、書いてもエラーにならないが、何もしない（インタプリタでも compiler3 でも）。

- `ignore`・`ignorable`
- `optimize`（`speed`・`safety`・`debug`・`space`）
- `inline`・`notinline`
- `special`（**注意**: 効かない）

```lisp
(defun sp-get () (declare (special zz)) zz)
(defun sp-set () (let ((zz 10)) (declare (special zz)) (sp-get)))
(sp-set)   ; → エラー unbound variable: zz（CL なら 10）
```

ローカルな `(declare (special x))` は、まだない。動的な変数は `defvar`・`defparameter` で作る。
