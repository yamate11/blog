---
author: "yamate11"
title: "桁DPのライブラリ"
date: "2026-12-05T05:56:52+09:00"
# date_init: "2026-12-05"
tags: []
categories: ["topic"]
# categories: ["solution"]
summary: "DFAを意識的に書く桁DPの書き方にもとづくライブラリ"
showtoc: true
tocopen: true
---

(おことわり: 私の他のライブラリに依存しているので，これ単独では使えません)

## 概要

エントリ [桁DPのコーディング](https://yamate11.github.io/blog/posts/2021/07-06-digitdp/)
の方針でライブラリを書いた．

[ソース](https://github.com/yamate11/compprog-clib/blob/master/keta.cc)

正の整数を表す，不要な leading-zero の無い文字列を読む DFA を用意する．
「1以上ある整数以下の」整数を表す文字列であって，この DFA が受理するものの数を求めるのが基本的な機能である．

また，このような文字列 $s$ を引数に取る関数 $f$ であって，文字 $c$ に対して，
$f(s + c) = \alpha(s, c) f(s) + \beta(s, c)$
と書けるものについて，受理される $s$ に対する $f(s)$ の和を求めることもできる．
典型例としては，$f(s + c) = 10 f(s) + c$
で定義される $f$ を使うことで，受理されるものの数値としての和を求めることができる．
$f$ を複数個定義することもできる．その場合には，
$f_i(s + c) = \sum_{j} \alpha_{ij}(s, c) f_j(s) + \beta_i(s, c)$ 
と書けることが必要である．

## 使用法

### テンプレート

まず，このテンプレートを貼り付けて，`@@@` の部分を埋めていく．

```cpp
  // The following code was written based on a template described in my web page:
  // https://yamate11.github.io/blog/posts/2026/12-05-ketadp-library/

  string N; cin >> N;

  int base = 10;                // @@@ or 2 or whatever
  constexpr bool state_dynamic = false;   // @@@ or true if you have sparce states
  constexpr int dimsize = @@@;
  using state_tp = array<ll, dimsize>;
  state_tp dims{@@@};           // size for each dimension.  e.g. state_dp dims{10, 3};
  state_tp init_state{@@@};     // initial state
  using S = @@@;                // type for calculation;  typically Fp or ll
  using SS = S;                 // @@@ or array<S, 3> or whatever

  auto trans = [&]([[maybe_unused]] state_tp state,
                   [[maybe_unused]] bool az, 
                   [[maybe_unused]] ll d) -> state_tp {
    auto [@@@] = state;

    @@@
      
  };
  auto val_update = [&]([[maybe_unused]] state_tp state,
                        [[maybe_unused]] SS old_val, 
                        [[maybe_unused]] S old_num, 
                        [[maybe_unused]] bool az,
                        [[maybe_unused]] ll d) -> SS {
    auto [@@@] = state; 

    @@@

  };
  auto is_acc = [&]([[maybe_unused]] state_tp state) -> bool {
    auto [@@@] = state;

    @@@

  };
  auto kdp = make_ketaDP<S, SS, dimsize, state_dynamic>(base, dims, init_state, trans, val_update, is_acc);
  auto vals = kdp.run(N);
  cout << vals.num << "\n"; // @@@ or vals.val or whatever
```

### テンプレートの説明

```cpp
  string N; cin >> N:
```

1以上N以下の整数に対して計算をする．N は文字列を用いる．

```cpp
  int base = 10;                // @@@ or 2 or whatever
```

10進法か2進法か (それ以外か) を指定する．

```cpp
  constexpr bool state_dynamic = false;   // @@@ or true if you have sparce states
```

状態を最初に全部作るか，必要に応じて作るか．前者は array で，後者は unordered_map で実装．
通常 false (前者) で良い．

```cpp
  constexpr int dimsize = @@@;
  using state_tp = array<ll, dimsize>;
```

`dimsize` は状態の次元．1つの状態は，`state_tp` 型で表現される．

たとえば
「[ジグザグ数](https://atcoder.jp/contests/joi2012yo/tasks/joi2012yo_f)」では，
「末尾の数字」と「上昇・下降・先頭」と「Mで割った剰余」の3つを表現したいので，
`dimsize` は 3 にとる．状態 `state_tp s;` について `auto [digit, direction, mod] = s;` というように使うことになる．

多くの場合 `dimsize` の値は $1$ だろうが，その場合にも状態は `ll` ではなく，
`array<ll, 1>` で表される．

```cpp
  state_tp dims{@@@};           // size for each dimension.  e.g. state_dp dims{10, 3};
```

各次元のサイズ．ジグザグ数の例では，`dims{10, 3, M}` と指定すれば良い．

```cpp
  state_tp init_state{@@@};     // initial state
```

初期状態．空文字列に対する状態を指定する．

適当な初期状態があればもちろんそれを指定するし，なければ任意に選んで良い (後述 az フラグを参照)．

```cpp
  using S = @@@;                // type for calculation;  typically Fp or ll
```

計算に用いる型．この型で文字列の数を表すので，実質上，`ll` か `Fp` しか指定できない．

```cpp
  using SS = S;                 // @@@ or array<S, 3> or whatever
```

文字列の数のほかに，各状態で管理する数値を格納する型．
「文字列の数」も当然各状態で管理する必要があるが，それはライブラリが面倒をみる．
ここでは，それ以外の数値を格納する型を指定する．

* 典型的なのは，「... を満たす数値の和」を求めるとき．
  その状態にある文字列が表す数値の和を保存したいので，`SS` として `S` を指定する．
* 格納するものがないことも多い．現在の実装では特に配慮していないので，`SS` としては `S` を指定しておく(ダミー)．
* n 種類を格納する場合には，`array<S, n>` を指定する．
* その他の型が指定されることは想定していない．

```cpp
  auto trans = [&]([[maybe_unused]] state_tp state,
                   [[maybe_unused]] bool az, 
                   [[maybe_unused]] ll d) -> state_tp {
    auto [@@@] = state;
    @@@
  };
```

遷移関数．状態 `state` で数字 `d` を読んだときに遷移する状態を返す．
* `d` は `char` ではなく `ll` で与えられる．
* 返す型は `state_tp` なので，`dimsize` が 1 であっても，`return 8;` などではなく，
  `return {8};` などと書く必要がある．
* 与えられる現在の状態 `state` も同じ型なので，`auto [k] = state;` などと書いて取り出す．  
* 引数 az には，初期状態 (空文字列) のときには true が，そうでないときには false が与えられる．
  適切な初期状態があるときにはこのフラグは使わなくてすむ．

特別な返却値として `dims` (各次元のサイズ) を返すこともできる．
これは，特定の不受理状態で，そこからの遷移はセルフループのみであるものを表す．


```cpp
  auto val_update = [&]([[maybe_unused]] state_tp state,
                        [[maybe_unused]] SS old_val, 
                        [[maybe_unused]] S old_num, 
                        [[maybe_unused]] bool az,
                        [[maybe_unused]] ll d) -> SS {
    auto [@@@] = state; 
    @@@
  };
```

各状態で管理する数値の遷移にともなう更新を表す関数

* `state`, `az`, `d` は 関数 `trans` と同じ．
* `old_val` は，遷移元の状態に格納されている数値 (群)．
* `old_num` は，遷移元の状態に格納されている「文字列の数」

この関数 `val_update` は，だいたい，冒頭に述べた $f$ を実装する．
$f(s + c) = \alpha f(s) + \beta$ として，
$\alpha$ に `old_val` を乗じたものに，
<span style="color: red;"> __$\beta$ に `old_num` を乗じて__</span>
加えたものを返却する．
冒頭にあげた，数値としての和を得る場合であれば，
`return 10 * old_val +`<span style="color: red;">`d * old_num;`</span> となる．
これは，格納されているものが該当する文字列に対する$f$の値の和であって，
$\sum_{s} f(s + c) = \alpha \sum_s f(s) + \beta \sum_s 1$
となるからである．

$f$ が複数個ある場合も同じで，
$f_i(s + c) = \sum_{j} \alpha_{ij} f_j(s) + \beta_i$
であれば，$\beta_i$ に `old_num` を乗じる．

```cpp
  auto is_acc = [&]([[maybe_unused]] state_tp state) -> bool {
    auto [@@@] = state;
    @@@
  };
```

状態が受理状態であるか (true) そうでないか (false) を返す．
なお，初期状態の受理/不受理は意味がない．(1以上の整数を扱うから)

```cpp
  auto kdp = make_ketaDP<S, SS, dimsize, state_dynamic>(base, dims, init_state, trans, val_update, is_acc);
  auto vals = kdp.run(N);
  cout << vals.num << "\n"; // @@@ or vals.val or whatever
```

このコードで計算が行われる．最終行の `vals.num` は，受理される整数の数を表す．
$f$ の和を求める場合には，代わりに `vals.val` を用いる．

なお，N には正の整数を表す文字列を与える必要があるが，例外として `""` と `"0"` は許している．
これらが与えられたときの返却値は num も val も ゼロクリアされている．

## ユーティリティ

```cpp
string keta_util::string_dec(const string& s)
string& keta_util::string_dec_self(string& s)
string keta_util::string_inc(const string& s)
string& keta_util::string_inc_self(string& s)
```

「$A$ 以上 $B$ 以下の数で...」といった場合には，$B$ 以下の答から$A - 1$ 以下の答を引くことになる．
文字列に対して$1$減らしたり増やしたりする関数である．`_self` つきは，引数自体を変更する．
ついてないものは，計算結果を返す．

## デバッグ

### トレース

ソースコード中に次を指定すると，遷移や状態のトレースが，標準エラー出力に出力される．
大量になる可能性があるので，リダイレクトした方が良い．

```cpp
  SET_DEBUG_LEVEL(4);
```

止めるには，次のようにする．

```cpp
  SET_DEBUG_LEVEL(1);
```

4 の代わりに 2 や 3 を指定すると，出力される量が減る．

### 正解比較

ketaDP に，次のメンバ関数がある:

```cpp
bool cmp_single(ll upto, auto exp) const
```

exp にはつぎのかたちの関数を指定する:

```cpp
    auto exp = [&](const string& n) -> tuple<state_tp, SS, bool> { ... };
```

つまり，正の整数を表す文字列 $n$ を受け取って，次を返す関数である:
* その文字列が属すべき状態 $s$
* この整数に対する $f$ の値
* $s$ が受理状態かどうか

upto には整数を指定する．

この関数 cmp_single は，1 以上 upto 以下の整数に対し，その整数を表す文字列1つをオートマトンに読ませ，
最終的に遷移した状態 $s$ と $f$ の値と $s$ が受理状態かどうかを計算し，exp による結果と比較する．
異なる結果となる整数がみつかった場合には，トレース情報を標準エラー出力に出力して，false を返す．
upto までのすべての整数で比較結果が一致した場合には true を返す．


## 例

### TPDC E - 数

[問題へのリンク](https://atcoder.jp/contests/tdpc/tasks/tdpc_number)

問題概要: N 以下の正整数であって、十進法表記したときの各桁の数の和が 
D の倍数であるものの個数を mod 1,000,000,007 で求めよ

```cpp
  using Fp = FpA;

  auto solve = [&](ll D, const string& N) {
    int base = 10;
    constexpr bool state_dynamic = false;
    constexpr int dimsize = 1;
    using state_tp = array<ll, dimsize>;
    state_tp dims{D};
    state_tp init_state{0};
    using S = Fp;
    using SS = S;

    auto trans = [&](state_tp state, bool, ll d) -> state_tp {
      auto [k] = state;
      return {(k + d) % D};
    };
    auto val_update = [&](state_tp, SS, S, bool, ll) -> SS { return 0; };
    auto is_acc = [&](state_tp state) -> bool {
      auto [k] = state;
      return k == 0;
    }
    auto kdp = make_ketaDP<S, SS, dimsize, state_dynamic>(base, dims, init_state, trans, val_update, is_acc);
    auto vals = kdp.run(N);
    return vals.num;
  };

  assert(solve(3, "100") == 33);
  assert(solve(7, "123456789012345678901234567890") == 468357804);
```

### 第11回日本情報オリンピック予選 F - ジグザグ数

[問題へのリンク](https://atcoder.jp/contests/joi2012yo/tasks/joi2012yo_f)

問題概要: 2947 や 513 や 4 のように，増加と減少を交互に繰り返す数をジグザグ数と呼ぶ．5228 や 44 はジグザグ数ではない．
$A$ 以上 $B$ 以下の $M$ の倍数のジグザグ数の個数を mod 10000 で求めよ．
$1 \leq A \leq B \leq 10^{500}$，$1 \leq M \leq 500$．

```cpp
  using Fp = FpG<10000, ll>;
  const ll FIRST = 0;
  const ll UP = 1;
  const ll DOWN = 2;

  auto solve = [&](const string& A, const string& B, ll M) -> Fp {
    int base = 10;
    constexpr bool state_dynamic = false;
    constexpr int dimsize = 3;
    using state_tp = array<ll, dimsize>;
    state_tp dims{10, 3, M};
    state_tp init_state{0, 0, 0};
    using S = Fp;
    using SS = S;

    auto trans = [&](state_tp state, bool az, ll d) -> state_tp {
      auto [k, tp, m] = state;
      auto bottom = dims;
      if (az) return {d, FIRST, d % M};
      else {
        ll new_m = (m * 10 + d) % M;
        if (tp == FIRST) {
          if (d > k) return {d, UP, new_m};
          else if (d < k) return {d, DOWN, new_m};
          else return bottom;
        }else if (tp == UP) {
          if (d < k) return {d, DOWN, new_m};
          else return bottom;
        }else if (tp == DOWN) {
          if (d > k) return {d, UP, new_m};
          else return bottom;
        }else assert(0);
      }
    };
    auto val_update = [&](state_tp, SS, S, bool, ll) -> SS { return 0; };
    auto is_acc = [&](state_tp state) -> bool {
      auto [k, tp, m] = state;
      return m == 0;
    };
    auto kdp = make_ketaDP<S, SS, dimsize, state_dynamic>(base, dims, init_state, trans, val_update, is_acc);
    Fp vB = kdp.run(B).num;
    Fp vA = kdp.run(keta_util::string_dec(A)).num;
    return vB - vA;
  };

  assert(solve("100", "200", 5) == 13);
  assert(solve("6", "1234567", 3) == 246);
```



### AWC0200 M - なめらか部分文字列

[問題へのリンク](https://atcoder.jp/contests/awc0200/tasks/awc0200_m)

問題概要:
  $0 \leq D \leq 9$ なる $D$ が与えられる．
  非負整数は，十進表記で隣り合う数の差の絶対値がすべて $D$ 以下のとき，「なめらかな数」という．
  正の整数 $x$ に対し，$f(x)$ を，
  「$x$ の十進表記の連続部分列であって，leading-zero を除いた文字列が表す非負整数がなめらかな数であるものの数」
  で定義する (部分列は位置で区別する)．
  正整数 $N$ ($N \leq 10^{10^5}\\;$) が与えられるので，$f(1) + \dots + f(N)$ を mod $10^9 + 7$ で求めよ．

考察:

* f(s) = (問題で定義されているもの)
* g(s) = (s の suffix t であって，t は t1 と t2 の連結で，t1 は '0' のみからなり，t2 は ('0' をふくむかもしれず) なめらか と表せるような t の最長の長さ)
* h(s) = (s の suffix であって，'0' のみからなるものの最長の長さ)

と定義すると，次のようになる．

* $g(s + d) = g(s) + 1\qquad$ (if $|\text{tail}(s) - d| \leq D$)
* $g(s + d) = h(s) + 1\qquad$ (if $|\text{tail}(s) - d| > D$)
* $f(s + d) = f(s) + g(s + d)$
* $h(s + d) = h(s) + 1\qquad$ (if $d = 0$)
* $h(s + d) = 0\qquad$ (if $d \not= 0$)

これを実装すると次のようになる．

```cpp
  using Fp = FpA;
  int base = 10;
  constexpr bool state_dynamic = false;
  constexpr int dimsize = 1;
  using state_tp = array<ll, dimsize>;
  state_tp dims{10};
  state_tp init_state{0};
  using S = Fp;
  using SS = array<S, 3>;

  auto solve = [&](const string& N, ll D) -> S {
    auto trans = [&](state_tp, bool, ll d) -> state_tp { return {d}; };
    auto val_update = [&](state_tp state, SS old_val, S old_num, bool az, ll d) -> SS {
      auto [x] = state; 
      auto [old_f, old_g, old_h] = old_val;
      Fp g = az ? old_num : abs(x - d) <= D ? old_g + old_num : old_h + old_num;
      Fp f = old_f + g;
      Fp h = d == 0 ? old_h + old_num : Fp(0);
      return {f, g, h};
    };
    auto is_acc = [&](state_tp) -> bool { return true; };
    auto kdp = make_ketaDP<S, SS, dimsize, state_dynamic>(base, dims, init_state, trans, val_update, is_acc);
    auto [f, g, h] = kdp.run(N).val;
    return f;
  };

  assert(solve("20", 1) == 34);
  assert(solve("101", 0) == 206);
  assert(solve("3141592653589793238462643383279", 2) == 584892474);
  assert(solve("12345678901234567890123456789012345678901234567890123456789012345678901234567890", 4) == 940477512);
  assert(solve("1", 9) == 1);
```