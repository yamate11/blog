---
author: "yamate11"
title: "尺取り法ライブラリ"
date: "2026-12-28T06:20:00+09:00"
date_init: "2026-06-30T13:47:37+09:00"
tags: []
categories: ["topic"]
# categories: ["solution"]
# summary: "要約を書いておく．ここには問題タイトル等は不要" 
showtoc: true
tocopen: false
---

尺取法ライブラリ ([ソース](https://yamate11.github.io/blog/posts/2026/06-30-two-pointer/)) の使用法

## 概要

単調性を持つ条件を尺取法で処理するためのライブラリ．

* ポインタ $l, r \in [0, N]$ によって，半開区間 $I = [l, r)$ を表現するとき
    * 各 $l$ に対し，最初に条件 $P(I)$ が成り立つ $r$ に対し，処理を行う: パターン1
    * 各 $l$ に対し，最後に条件 $P(I)$ が成り立つ $r$ に対し，処理を行う: パターン2
* 区間を表現するとは限らない2つのポインタ
  $l \in [\min_l, \max_l]$ と $r \in [\min_r, \max_r]$ を動かすときは，一般形を使う．

## テンプレート

```cpp
  // The code below is based on a template written in my web page:
  // https://yamate11.github.io/blog/posts/2026/06-30-two-pointer/

  ll N = @@@;     // typically from input
  // ...
  // ll ans = 0;  

  // procedure just before l is incremented
  auto inc_l = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    return;
  };

  // procedure just before r is incremented
  auto inc_r = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    return;
  };

  // the condition
  auto cond = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> bool {  
    return @@@;
  };

  // updating the answer
  auto proc = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {
    // ans += r - l;
    return;
  };

  // erase except for one
  run_tp_first_itvl(   N, cond, proc, inc_l, inc_r);
  run_tp_first_itvl_ne(N, cond, proc, inc_l, inc_r);
  run_tp_last_itvl(    N, cond, proc, inc_l, inc_r);
  run_tp_last_itvl_ne( N, cond, proc, inc_l, inc_r);
```

## テンプレートの説明

```cpp
  ll N = @@@;     // typically from input
  // ...
  // ll ans = 0;  
```

ここで指定した $N$ に対し，$[0, N)$ の部分区間が尺取りの対象となる．
部分区間は，この後で記述する関数群の引数 $l, r$ によって半開区間 $[l, r)$ として表現される．
後述の `inc_r`, `inc_l`, `cond`, `proc` が呼び出されるときには，
$0 \leq l \leq r \leq N - 1$ が成立する．
最後に呼び出す関数の選択によって，部分区間を空でない区間に制限することもでき，その場合には
$0 \leq l < r \leq N$ となる．

この後の関数内で値を管理するのに使用する変数なども定義する．
典型的には，答を足し込む変数 ans が必要であろう．

<!--
ユーザ定義データの
__初期値は最初の非空区間である $[0, 1)$ に対応したものにする__ 必要がある．
-->

```cpp
  // procedure just before l is incremented
  auto inc_l = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    return;
  };
```

$l$ を進めるタイミングで実行すべき内容を記述した関数を用意する．
なにかを数えているときに，範囲が狭まるのにともなって数が減る，などを想定している．
特になければテンプレートのまま (なにもしない) で良い．

この関数は，$l$ がインクリメントされる直前に呼び出される．

```cpp
  // procedure just before r is incremented
  auto inc_r = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    return;
  };

```

$r$ を進めるタイミングで実行すべき内容を記述した関数を用意する．
なにかを数えているときに，範囲が広がるのにともなって数が増える，などを想定している．
特になければテンプレートのまま (なにもしない) で良い．

この関数は，$r$ がインクリメントされる直前に呼び出される．
呼出時には $r$ の値は最大値 (半開の場合は $N$，閉の場合は $N - 1$) よりも小さい．

なお，$l$ をインクリメントした結果 $l \leq r$ や (非空の場合の) $l < r$ という制約が破れることのないように，
必要な場合には $l$ より $r$ を先にインクリメントする (当然 `inc_r` も呼ばれる) ようになっている．

```cpp
  // the condition
  auto cond = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> bool {  
    return @@@;
  };

```

条件が成り立つかどうか判定する関数を用意する．
成り立てば true を，成り立たなければ false を返すように書く．

```cpp
  // updating the answer
  auto proc = [&]([[maybe_unused]] l, [[maybe_unused]] r) -> void {
    // ans += r - l;
    return;
  };

```

答のアップデート方法 (典型的には，変数 ans に値を足し込む) を指定する関数を用意する．

この関数は，次のように呼び出される．

* パターン1では，各 $l$ に対して条件を成り立たせる最小の $r$ を引数として呼ばれる．
* パターン2では，各 $l$ に対して条件を成り立たせる最大の $r$ を引数として呼ばれる．

いずれも，そのような $r$ が存在しない場合には呼ばれない．
特に，パターン2では引数 r に
__最後に条件が成り立った時の $r$ の値__ が渡されることに注意する．
現在内部的に保持している $r$ の値
(条件が成り立たない最小の値．ただし $r$ の最大値で条件が成り立った時には最大値のまま)
とは一般には __異なる__．

答の計算にユーザ定義データを用いている場合には，proc 関数が呼ばれたときのその値は，
最後に条件が成り立った時の値とは一般には異なることに注意が必要である．

* cond 関数で条件が成り立つたびに，該当データを適当な場所に保管しておき，proc 関数ではそのデータを参照する
  方法が考えられる．データが $l$ の値に依存しないのであれば，これで問題無いはずである．
* データを $r$ を更新する前の状態に戻す方法があれば，proc 関数の中で一旦戻すことも考えられる．
  この場合，proc に渡された $r$ が最大値である場合には，更新は行われていないことに留意する必要がある．

```cpp
  // erase except for one
  run_tp_first_itvl(   N, cond, proc, inc_l, inc_r);
  run_tp_first_itvl_ne(N, cond, proc, inc_l, inc_r);
  run_tp_last_itvl(    N, cond, proc, inc_l, inc_r);
  run_tp_last_itvl_ne( N, cond, proc, inc_l, inc_r);
```

上で用意した変数，関数を引数にしてライブラリ関数を呼び出すことで，尺取が実行される．
関数名は `run_tp_A_itvl[_ne]` である．

* A の first はパターン1 (最初に成り立つ r を処理)，last はパターン2 (最後に成り立つ r を処理)
  を意味する．
* `_ne` がついている関数は，非空区間を意味する．$0 \leq l < r \leq N$ の制約が課される．
  初期値としては，$l = 0, r = 1$ が与えられる．ユーザ定義データも，この区間に対応するものから始める必要がある
  （`inc_r(0, 0)` を呼ぶのが簡単かもしれない）．
* `_ne` がついていない関数での制約は，$0 \leq l \leq r \leq N$ である．
  たとえば $l = 2, r = 2$ と $l = 3, r = 3$ は別のものとして扱われる．


## 一般形

### テンプレートパラメタ

* `last_flag`: TP_FIRST ならパターン1 (最初に成り立つrを処理)，TP_LAST ならパターン2 (最後に成り立つ r を処理)
* `itvl_kd`: 整数．意味は次の通り．
    * TP_ITVL_NONE ... $l$，$r$ の大小関係に制限無し
    * TP_ITVL_LE ... $l \leq r$ に制限．
    * TP_ITVL_LT ... $l < r$ に制限．

### 構築子

```cpp
two_pointer(ll l_min, ll l_max, ll r_min, ll r_max)
```

$l$ と $r$ の範囲を指定する．

### run 関数

```
void run(auto cond, auto proc, auto inc_l, auto inc_r)
```

テンプレートの説明を参照．`inc_l` と `inc_r` は省略可能．

## 例題

### ABC032-C

[ABC032-C - 列](https://atcoder.jp/contests/abc032/tasks/abc032_c)

$K$ と列 $(S_i)$ が与えられる．$S_i \times S_{i + 1} \times \dots S_{j} \leq K$
となる $(i, j)$ について，長さ $j - i + 1$ の最大値を求める．

```cpp
```

### ABC229-D

[ABC229-D - Longest X](https://atcoder.jp/contests/abc229/tasks/abc229_d)

`X` と `.` からなる文字列が与えられる．`.` を `X` に置き換えることが最大 $K$ 回できる．
このあとで `X` を最大何個連続させられるか．

```cpp
  string S; cin >> S;
  ll K; cin >> K;
  ll N = ssize(S);
  ll ans = 0;
  ll numDots = 0;
  auto inc_l = [&](ll l, ll) -> void { if (S[l] == '.') numDots--; };
  auto inc_r = [&](ll, ll r) -> void { if (S[r] == '.') numDots++; };
  auto cond = [&](ll, ll) -> bool { return numDots <= K; };
  auto proc = [&](ll l, ll r) -> void { updMax(ans, r - l); };
  run_tp_last_itvl(N, cond, proc, inc_l, inc_r);
  cout << ans << "\n";
```

### ABC246-D

[ABC246-D - 2-variable Function](https://atcoder.jp/contests/abc246/tasks/abc246_d)

整数 $N$ ($0 \leq N \leq 10^{18}$) が与えられる．次を満たす最小の整数 $X$ を求めよ．

* $X \geq N$
* 非負整数の組 $(a, b)$ で，$X = a^3 + a^2b + ab^2 + b^3$ を満たすものが存在する．

```cpp
  ll N; cin >> N;
  ll lim = llroot(N, 3) + 1;  // llroot(N, 3) は，e <= N^{1/3} < e + 1 となる整数 e
  ll ans = lim * lim * lim;
  
  auto f = [&](ll l, ll r) -> ll {
    ll rr = lim - r;
    return   l * l * l   +   l * l * rr   +   l * rr * rr   +   rr * rr * rr;
  };
  auto cond = [&](ll l, ll r) -> bool { return f(l, r) >= N; };
  auto proc = [&](ll, ll) -> void { updMin(ans, f(l, r); };
  two_pointer<TP_LAST> tp(0, lim, 0, lim);
  tp.run(cond, proc);
  cout << ans << "\n";
```



### ABC369-C

[ABC369-C - Count Arithmetic Subarrays](https://atcoder.jp/contests/abc369/tasks/abc369_c)

$[l, r]$ で，$A_l, A_{l + 1}, \dots, A_r$ が等差数列となるものを数える．

```cpp
```

### ARC022-B

[ARC022-B - 細長いお菓子](https://atcoder.jp/contests/arc022/tasks/arc022_2)

$A_l, A_{l + 1}, \dots, A_r$ に重複が無い $[l, r]$ について，$r - l + 1$ の最大値．


```cpp
```

### AWC0219-D

[AWC0219-D - 番号が重ならない取り除き方](https://atcoder.jp/contests/awc0219/tasks/awc0219_d)

$N$ 枚のカードが1列に並んでおり，左から $i$ 番目のカードには整数 $A_i$ が書かれている．
空でない連続した区間であって，その区間のカードを取り除くと残ったカードの番号がすべて異なることになるものの数を求めよ．

```cpp
  ll N; cin >> N;
  vector<ll> A(N);
  unordered_map<ll, ll> mp;
  ll dup_cnt = 0;
  REP(i, 0, N) {
    cin >> A[i];
    if (mp[A[i]]++ == 1) dup_cnt++;
  }
  ll ans = 0;
  auto inc_l = [&](ll l, ll) { if (mp[A[l]]++ == 1) dup_cnt++; };
  auto inc_r = [&](ll, ll r) { if (--mp[A[r]] == 1) dup_cnt--; };
  auto cond = [&](ll, ll) -> bool { return dup_cnt == 0; };
  auto proc = [&](ll, ll r) { ans += N + 1 - r; };
  inc_r(0, 0);
  run_tp_first_itvl_ne(N, cond, proc, inc_l, inc_r);
  cout << ans << "\n";
```


----

keywords: two pointers two-pointer technique
