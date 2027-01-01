---
author: "yamate11"
title: "尺取り法ライブラリ"
date: "2026-12-31"
date_init: "2026-06-30T13:47:37+09:00"
tags: []
categories: ["topic"]
# categories: ["solution"]
# summary: "要約を書いておく．ここには問題タイトル等は不要" 
showtoc: true
tocopen: false
---

尺取法ライブラリ twoPointer ([ソース](https://yamate11.github.io/blog/posts/2026/06-30-two-pointer/)) の使用法を説明する．

狭いところで成り立つ性質については，両端を __大きな所から始めて減らしながら__ 探索することが大きな特徴である
(広いところで成り立つ性質については，普通通り，両端を小さな所から始めて増やしながら探索する)．
こうすることで，どちらの場合でも __性質が初めて成り立つところ__ が探している場所になる．

## 前提

以下のコードでは，次が宣言されているものとする

```cpp
using namespace std;
using ll = long long;
```


## 概要

単調性を持つ条件 $P(l, r)$ を尺取法で処理するためのライブラリ．
$P$ の性質に応じて，2通りのパターンがある．

* パターン1:
    * $P(l, r), \\; l' \leq l, \\; r \leq r' \implies P(l', r')$ である場合．
    * 各 $l$ に対し，$P(l, r)$ が成り立つ最小の $r$ で何らかの処理をする．
    * 探索は最小の $(l, r)$ からはじめ，$l$，$r$ を __増やしながら__ $P(l, r)$ の真偽を判定していく．
* パターン2:
    * $P(l, r), \\; l \leq l', \\; r' \leq r \implies P(l', r')$ である場合．
    * 各 $l$ に対し，$P(l, r)$ が成り立つ最大の $r$ で何らかの処理をする．
    * 探索は最大の $(l, r)$ からはじめ，$l$，$r$ を __減らしながら__ $P(l, r)$ の真偽を判定していく．

$[l, r)$ が半開区間を表現するとき ($0 \leq l \leq r \leq N$) に限る探索を行うことや，
空でない半開区間 ($0 \leq l < r \leq N$) に限る探索を行うこともできる．
そのような制約を付けないことも可能である．

## 基本的な使い方

以下では，半開区間を表す場合だけに限る使い方の説明をする．

まず，パターンは 1 か 2 か．空区間を扱うかどうか確認する．

次に，処理は l, r (と最初に設定するデータ) だけで記述できるか，それとも，
尺取の進行にともなって更新していくユーザ定義補助データが必要かを確認する．

* l, r だけで足りるのなら，2つのコールバック関数を定義すれば良い．
    * `cond(l, r)` ... 条件判定を行う 
    * `proc(l, r)` ... 答の更新を行う 
* 補助データが必要なら，`cond`，`proc` に加えて，次の2つのコールバック関数も定義する．
    * `next_l(l, r)` ... $l$ が 1 増える/減る ときに補助データを更新する 
    * `next_r(l, r)` ... $r$ が 1 増える/減る ときに補助データを変更する 

最後に，コールバック関数などを引数にして，実行関数を呼び出す．

## テンプレート

下のテンプレートをコピー・ペーストして編集する．
確実に修正が必要な部分には `@@@` マークを付している．

```cpp
  // The code below is based on a template written in my web page:
  // https://yamate11.github.io/blog/posts/2026/06-30-two-pointer/

  ll N = @@@;                    // l and r move from 0 to N, inclusive.
  ll/modint/whatever ans = @@@;  // You usually need a variable for the answer.
  // ll sum = 0;                 // Define aux data if needed.

  // update aux data when l is changed.
  // l is BEFORE inc (pattern 1) or AFTER dec (pattern 2)
  auto next_l = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    // sum -= A[l];  // pattern 1
    // sum += A[l];  // pattern 2
  };

  // update aux data when r is changed.
  // r is BEFORE inc (pattern 1) or AFTER dec (pattern 2)
  auto next_r = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    // sum += A[r];  // pattern 1
    // sum -= A[r];  // pattern 2
  };

  // the condition
  auto cond = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> bool {  
    return @@@;
  };

  // updating the answer
  auto proc = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {
    @@@;
    // ans += r - l;
  };

  // Choose one.
  @@@;
  // constexpr bool direction = TP_INC;   // pattern 1
  // constexpr bool direction = TP_DEC;   // pattern 2
  
  // Choose one.
  @@@;
  // constexpr bool non_empty = false;    // allow empty intervals
  // constexpr bool non_empty = true;     // prohibit empty intervals

  { // If needed, remove or edit this block.
    if constexpr (non_empty) {
      if constexpr      (direction == TP_INC) next_r(0, 0);
      else if constexpr (direction == TP_DEC) next_l(N - 1, N);
    }
  }

  run_tp_itvl<direction, non_empty>(N, cond, proc, next_l, next_r);
```

## テンプレートの説明

```cpp
  ll N = @@@;                    // l and r move from 0 to N, inclusive.
  ll/modint/whatever ans = @@@;  // You usually need a variable for the answer.
  // ll sum = 0;                 // Define aux data if needed.
```

尺取りの対象が $[0, N)$ の部分区間となる $N$ を指定する．
部分区間は，
この後で記述するコールバック関数群の引数 $l, r$ によって，半開区間 $[l, r)$ として表現される．
常に $0 \leq l \leq r \leq N$ が成立する．
空でない区間に制限するときには，常に $0 \leq l < r \leq N$ が成立する．

コールバック関数内で値を管理するのに使用する変数なども定義する．
おそらく，答を足し込む変数 ans は必要であろう．
また，尺取りの間なんらかの値を管理するユーザ定義補助データが必要であれば，ここで定義する．
例としては，部分区間の和，部分区間に現れる数の集合などがある．


```cpp
  // update aux data when l is changed.
  // l is BEFORE inc (pattern 1) or AFTER dec (pattern 2)
  auto next_l = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    // sum -= A[l];  // pattern 1
    // sum += A[l];  // pattern 2
  };

  // update aux data when r is changed.
  // r is BEFORE inc (pattern 1) or AFTER dec (pattern 2)
  auto next_r = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    // sum += A[r];  // pattern 1
    // sum -= A[r];  // pattern 2
  };
```

ユーザ定義補助データを用いる時には，
$l$ と $r$ を進めるタイミングでデータを更新するためのコールバック関数 `next_l` と `next_r` を定義する．
用いないときにはテンプレートのままでよい (削除しなくても良い)．

引数 `l`，`r` は，__パターン1では増加前の値__，__パターン2では減少後の値__ をとる．
変更前の値を $l, r$，変更後の値を $l', r'$ とすれば，
どちらのパターンでも $0 \leq l \leq r \leq N$ と $0 \leq l' \leq r' \leq N$ の両方が成立する．
非空区間に限る場合にはさらに $l < r$ と $l' < r'$ が成立する．

```cpp
  // the condition
  auto cond = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> bool {  
    return @@@;
  };
```

条件が成り立つかどうか判定するコールバック関数 `cond` を用意する．
成り立てば true を，成り立たなければ false を返すように書く．

```cpp
  // updating the answer
  auto proc = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {
    @@@;
    // ans += r - l;
  };
```

答の更新方法 (たとえば，変数 ans になにかを足し込む) を指定する関数 `proc` を用意する．
この関数は，次のように呼ばれる．
* パターン1: 各 $l$ に対して，条件が成り立つ最小の $r$ が引数になる．
* パターン2: 各 $l$ に対して，条件が成り立つ最大の $r$ が引数になる．

そのような $r$ が存在しない場合には呼ばれない．

```cpp
  // Choose one.
  @@@;
  // constexpr bool direction = TP_INC;   // pattern 1
  // constexpr bool direction = TP_DEC;   // pattern 2

  // Choose one.
  @@@;
  // constexpr bool non_empty = false;    // allow empty intervals
  // constexpr bool non_empty = true;     // prohibit empty intervals

```

パターン1 か パターン2 か，空区間を許すかどうかに応じて，どちらかを有効にする．
  
```cpp
  { // If needed, remove or edit this block.
    if constexpr (non_empty) {
      if constexpr      (direction == TP_INC) next_r(0, 0);
      else if constexpr (direction == TP_DEC) next_l(N - 1, N);
    }
  }
```

この部分は，ユーザ補助データを用い，かつ，探索を非空区間のみに限る場合に関係する．
そうでない場合にはテンプレートのままで良い．

次の `run_*` 関数を呼ぶ前に，
データを $(l, r)$ の初期値に対応したものにしておく必要がある．
非空区間に限る場合の初期値は，パターン1では $(0,1)$，パターン2では $(N - 1,N)$ である．
`next_r(0, 0)` や `next_l(N - 1, N)` を呼ぶことで，これが実現できることが多い．
上のコードはそのように書いている．

はじめから自分でデータを初期値に合わせて設定している場合や，
`next_r(0, 0)` や `next_l(N - 1, N)` の実行が不適切な場合などには，
この部分を削除・変更する必要があるかもしれない．


```cpp
  run_tp_itvl<direction, non_empty>(N, cond, proc, next_l, next_r);
```

引数 `next_l`, `next_r` は省略可能である．また，`non_empty` の既定値は false である．

この関数を呼ぶことで，尺取が実行される．`run` の実行は，次のように行われる．

まず，$(l, r)$ を初期値に設定する．これは，
空区間を許す場合にはパターン 1/2 に応じて $(0,0)$ / $(N,N)$ であり，
許さない場合には $(0,1)$ / $(N-1,N)$ である．
その後，基本的には，$l$ を1つずつ 増やし/減らし ながら
`cond(l, r)` が成り立つまで $r$ を1つずつ 増やし/減らし ていき，
成り立ったら `proc(l, r)` を実行する．
ただし，移動すると順序制約
($l \leq r$ のこと．空区間を許さない場合には $l < r$ のこと)
が成り立たなくなってしまう場合には，$l$ と $r$ の移動順を入れ替えることで，
常に順序制約が満たされるようにする．

4つのコールバック関数それぞれに対して，次が保証される．

* 引数 $l$ と $r$ の値は区間 $[0, N]$ 内にあり，順序制約が満たされる．
* 同一の引数組は1度しか呼ばれず，呼ばれる順序は $(l, r)$ の辞書式順序で 昇順/降順 である．
  


## 一般形

### 概要

```cpp
  run_tp<dir>(l_min, l_max, r_min, r_max, cond, proc, next_l, next_r, constr);
```

### テンプレートパラメタ

* `dir` はブール値である．設定可能な値と意味は次の通り
    * `TP_INC` (false) ... パターン1
    * `TP_DEC` (true) ... パターン2

### 引数

`l_min`, `l_max`, `r_min`, `r_max` は，$l$ と $r$ の動く範囲を指定する．

`cond`, `proc`, `next_l`, `next_r` については，テンプレートの説明を参照．
`next_l` と `next_r` は省略可能であり，その場合にはなにもしない関数が設定される．

`constr` は，制約を示す，$l$, $r$ を引数にとってブール値を返す関数に対応する．
`constr(l, r)` が true を返す $(l,r)$ のみが探索される．
制約関数は，単調でなければならない (パターン1またはパターン2．
条件判定関数のパターンと異なっていても良い)．
開始点では true を返さなければならない．

良く用いる制約を表す3つの構造体があらかじめ定義されているので，
これらのオブジェクトを `constr` の引数に用いることができる．

* `tp_constr_none`: 制約しない．
* `tp_constr_le`: $l \leq r$ に制限する．半開区間を表す際に用いる．
* `tp_constr_lt`: $l < r$ に制限する．非空半開区間を表す際に用いる．

`constr` は省略可能であり，その場合には制約はない．


## 例題

### 例題1

非負整数列 $A_0, \dots, A_{N - 1}$ と整数 $T$ が与えられる．
空でない連続部分列であって和が $T$ 以上であるものはいくつあるか．

```cpp
  ll solve(ll N, const vector<ll>& A, ll T) {
    vector<ll> S(N + 1);
    for (ll i = 0; i < N; i++) S[i + 1] = S[i] + A[i];
    ll ans = 0;
    auto cond = [&](ll l, ll r) { return S[r] - S[l] >= T; };
    auto proc = [&](ll, ll r) { ans += N - r + 1; };
    run_tp_itvl<TP_INC, true>(N, cond, proc);
    return ans;
  }
```

パターン1で，非空区間に限っている．
累積和を使えば，ユーザ定義補助データは不要である．

```cpp
  ll solve(ll N, const vector<ll>& A, ll T) {
    ll ans = 0;
    ll sum = 0;
    auto inc_l = [&](ll l, ll) { sum -= A[l]; };
    auto inc_r = [&](ll, ll r) { sum += A[r]; };
    auto cond = [&](ll, ll) { return sum >= T; };
    auto proc = [&](ll, ll r) { ans += N - r + 1; };
    inc_r(0, 0);
    run_tp_itvl<TP_INC, true>(N, cond, proc, inc_l, inc_r);
    return ans;
  }
```

累積和を用いずに，ユーザ定義補助データ `sum` を用いた解である．
区間 $[l, r)$ の和を表している．
初期値 $l = 0, r = 1$ の時には `sum` の値は `A[0]` であるべきで，
`inc_r(0, 0)` を呼ぶことでそれを実現している．

### 例題2

非負整数列 $A_0, \dots, A_{N - 1}$ と整数 $T$ が与えられる．
空でない連続部分列であって和が $T$ 未満であるものはいくつあるか．

```cpp
  ll solve(ll N, const vector<ll>& A, ll T) {
    vector<ll> S(N + 1);
    for (ll i = 0; i < N; i++) S[i + 1] = S[i] + A[i];
    ll ans = 0;
    auto cond = [&](ll l, ll r) { return S[r] - S[l] < T; };
    auto proc = [&](ll l, ll r) { ans += r - (l + 1) + 1; };
    run_tp_itvl<TP_DEC, true>(N, cond, proc);
    return ans;
  }
```

例題1を解いて，全非空区間数から引いても良いが，直接数えるとすると，
パターン2になる．

```cpp
  ll solve(ll N, const vector<ll>& A, ll T) {
    ll ans = 0;
    ll sum = 0;
    auto dec_l = [&](ll l, ll) { sum += A[l]; };
    auto dec_r = [&](ll, ll r) { sum -= A[r]; };
    auto cond = [&](ll, ll) { return sum < T; };
    auto proc = [&](ll l, ll r) { ans += r - (l + 1) + 1; };
    dec_l(N - 1 , N);
    run_tp_itvl<TP_DEC, true>(N, cond, proc, dec_l, dec_r);
    return ans;
  }
```

例題1と同様に，ユーザ定義補助データ `sum` を用いた解である．

<!--
### ABC032-C

[ABC032-C - 列](https://atcoder.jp/contests/abc032/tasks/abc032_c)

$K$ と列 $(S_i)$ が与えられる．$S_i \times S_{i + 1} \times \dots S_{j} \leq K$
となる $(i, j)$ について，長さ $j - i + 1$ の最大値を求める．

```cpp
```
-->

### 例題3

[ABC229-D - Longest X](https://atcoder.jp/contests/abc229/tasks/abc229_d)
の部分問題

`X` と `.` からなる長さ $N$ の空でない文字列 $S$ と，正整数 $K$ が与えられる．
$S$の連続部分列であって `.` を $K$ 個以下含むものの長さの最大値を求めよ．

```cpp
  ll solve(ll N, const string& S, ll K) {
    ll ans = 0;
    ll numDots = 0;
    auto dec_l = [&](ll l, ll) { if (S[l] == '.') numDots++; };
    auto dec_r = [&](ll, ll r) { if (S[r] == '.') numDots--; };
    auto cond = [&](ll, ll) { return numDots <= K; };
    auto proc = [&](ll l, ll r) { ans = max(ans, r - l); };
    run_tp_itvl<TP_DEC, false>(N, cond, proc, dec_l, dec_r);
    return ans;
  }
```

空列以外で条件を満たすものが必ずあるので，探索を非空区間に限る必要はない．

### AWC0219-D

[AWC0219-D - 番号が重ならない取り除き方](https://atcoder.jp/contests/awc0219/tasks/awc0219_d)

$N$ 枚のカードが1列に並んでおり，左から $i$ 番目のカードには整数 $A_i$ が書かれている．
空でない連続した区間であって，その区間のカードを取り除くと残ったカードの番号がすべて異なることになるものの数を求めよ．

```cpp
  ll solve(ll N, const vector<ll>& A) {
    ll ans = 0;

    // ユーザ定義補助データの初期化
    unordered_map<ll, ll> mp;   // 整数ごとの枚数
    ll dup_cnt = 0;             // 重複している数
    // 初期値は， [0, N) - [0, 1) での各枚数と重複数
    for (ll i = 1; i < N; i++) if (mp[A[i]]++ == 1) dup_cnt++;

    auto inc_l = [&](ll l, ll) { if (mp[A[l]]++ == 1) dup_cnt++; };
    auto inc_r = [&](ll, ll r) { if (--mp[A[r]] == 1) dup_cnt--; };
    auto cond = [&](ll, ll) -> bool { return dup_cnt == 0; };
    auto proc = [&](ll, ll r) { ans += N + 1 - r; };

    // inc_r(0, 0); // 呼ばない
    run_tp_itvl<TP_INC, true>(N, cond, proc, inc_l, inc_r);
    return ans;
  }
```

ユーザ定義補助データを用いて，かつ，非空区間に限る探索であるが，
初期状態 ($l = 0, r = 1$) に対応するデータを自分で構築しているので，
`run` の直前に `inc_r(0, 0)` は呼ばない．

### ABC246-D

[ABC246-D - 2-variable Function](https://atcoder.jp/contests/abc246/tasks/abc246_d)

整数 $N$ ($0 \leq N \leq 10^{18}$) が与えられる．次を満たす最小の整数 $X$ を求めよ．

* $X \geq N$
* 非負整数の組 $(a, b)$ で，$X = a^3 + a^2b + ab^2 + b^3$ を満たすものが存在する．

```cpp
  ll solve(ll N) {        
    ll L = llroot(N, 3) + 1;  // llroot(N, 3) は，e <= N^{1/3} < e + 1 となる整数 e
    ll ans = L*L*L;
  
    auto f = [&](ll a, ll b) -> ll { return a*a*a + a*a*b + a*b*b + b*b*b; };
    auto cond = [&](ll l, ll r) -> bool { return f(l, L - r) >= N; };
    auto proc = [&](ll l, ll r) -> void { ans = min(ans, f(l, L - r)); };

    run_tp<TP_DEC>(0, L, 0, L, cond, proc);
    return ans;
  }
```

一般形を使う．制約無し．

$N^{1/3}$ より大きな整数 $L$ をとる．
$f(a, b) = a^3 + a^2b + ab^2 + b^3$ として，
述語 $P(a, b)$ を $f(a, L - b) \geq N$ で定義すると，$P$ は $[0, L] \times [0, L]$ で単調である．
$b$ が $L$ から $0$ まで動くとき，$L - b$ は $0$ から $L$ までのすべての値を取るので，
これで必要な組合せは全部探索できる．

<!--

### ABC369-C

[ABC369-C - Count Arithmetic Subarrays](https://atcoder.jp/contests/abc369/tasks/abc369_c)

$[l, r]$ で，$A_l, A_{l + 1}, \dots, A_r$ が等差数列となるものを数える．

```cpp
  ll N;  cin >> N;
  vector<ll> A(N);   REP(i, 0, N) cin >> A[i];
  ll ans = 0;  
  auto cond = [&](ll l, ll r) -> bool {
    return l + 1 == r or A[l + 1] - A[l] == A[r - 1] - A[r - 2];
  };
  auto proc = [&](ll l, ll r) -> void { ans += r - l; };
  run_tp_itvl<TP_DEC, true>(N, cond, proc);
  cout << ans << "\n";
```

### ARC022-B

[ARC022-B - 細長いお菓子](https://atcoder.jp/contests/arc022/tasks/arc022_2)

$A_l, A_{l + 1}, \dots, A_r$ に重複が無い $[l, r]$ について，$r - l + 1$ の最大値．


```cpp
```
-->


### 第13回日本情報オリンピック本戦 C - バームクーヘン

[第13回日本情報オリンピック本戦 C - バームクーヘン](https://atcoder.jp/contests/joi2014ho/tasks/joi2014ho3)

正整数列 $A_0, \dots, A_{N - 1}$ ($N \geq 3$) が与えられる．
$A_{N + i} := A_i$ として，
$0 \leq a < b < c < N$ なる整数 $a, b, c$ に対する
$\min(A_a + \dots + A_{b - 1},\\; A_b + \dots + A_{c - 1},\\; A_c + \dots + A_{N + a - 1})$
の最大値を求めよ．

```cpp
ll solve(ll N, const vector<ll>& A) {
  vector<ll> S(2*N + 1);   // 2周分累積和
  REP(i, 0, 2*N) S[i + 1] = S[i] + A[i % N];

  ll z = 0;    // l, r, z が3つの分割点．
  auto balance = [&](ll l, ll r) -> void { while (S[z] - S[r] < S[l + N] - S[z]) z++; };
  auto best_rzl = [&](ll l, ll r) -> ll { return max(S[l + N] - S[z], S[z - 1] - S[r]); };

  ll ans = 0;  
  auto inc_l = [&](ll l, ll r) -> void { balance(l + 1, r); };
  auto inc_r = [&](ll l, ll r) -> void { balance(l, r + 1); };
  auto cond = [&](ll l, ll r) -> bool { return S[r] - S[l] >= best_rzl(l, r); };
  auto proc = [&](ll l, ll r) -> void { ans = max(ans, max(best_rzl(l, r), S[r-1] - S[l]));};

  balance(0, 0);
  run_tp_itvl<TP_INC>(N, cond, proc, inc_l, inc_r);
  return ans;
}
```

(「バームクーヘン」が見通しよく記述できて嬉しい)

2周分の累積和を $S$ とする．

2つの分割点 $l, r$ を決めた場合，$r$ と $N + l$ のほぼ中間に分割点 $z$ を置きたい．
正確には，$S[z] - S[r] \geq S[N + l] - S[z]$ が成り立つ最小の $z$ とする．
関数 `balance` がこれを実現する．
この $l, r$ に対する $[r, N + l)$ の最善の分割は，
balance 実行後の $z$ か $z - 1$ である．
分割した2部分の小さい方の値は，前者では $S[N + l] - S[z]$ で，後者では $S[z - 1] - S[r]$ で，
これらの大きい方が最善の分割値となる．関数 `best_rzl` がこれを実現する．

$l$ と $r$ で尺取をする．$l$ や $r$ を移動したら $z$ を移動する必要があるので，
`inc_l`, `inc_r` はそのように書く．引数 $l$ や $r$ には移動前の値が与えられることに注意．
$l$ に対して，$[l, r)$ の値が $[r, l + N)$ の最善分割値以上になるまで $r$ を移動すると，
この最善分割値と，その一つ前の $[l, r - 1)$ の値が，答の候補となる．

----

keywords: two pointers two-pointer technique
