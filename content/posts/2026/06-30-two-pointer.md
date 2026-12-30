---
author: "yamate11"
title: "尺取り法ライブラリ"
date: "2026-12-30T06:20:00+09:00"
date_init: "2026-06-30T13:47:37+09:00"
tags: []
categories: ["topic"]
# categories: ["solution"]
# summary: "要約を書いておく．ここには問題タイトル等は不要" 
showtoc: true
tocopen: false
---

a

尺取法ライブラリ twoPointer ([ソース](https://yamate11.github.io/blog/posts/2026/06-30-two-pointer/)) の使用法

## 概要

単調性を持つ条件を尺取法で処理するためのライブラリ．

* ポインタ $l, r \in [0, N]$ によって，半開区間 $I = [l, r)$ を表現するとき
    * 各 $l$ に対し，最初に条件 $P(I)$ が成り立つ $r$ に対し，処理を行う: パターン1
    * 各 $l$ に対し，最後に条件 $P(I)$ が成り立つ $r$ に対し，処理を行う: パターン2
* 区間を表現するとは限らない2つのポインタ
  $l \in [\min_l, \max_l]$ と $r \in [\min_r, \max_r]$ を動かすときは，一般形を使う．

## 準備

次を確認する．

* パターン1 (最初に条件が成り立つところで処理) かパターン2 (最後に条件が成り立つところで処理) か．
* 非空区間のみを扱うか．空区間も扱うか．

5つの関数 `cond`, `proc`, `inc_l`, `inc_r`, `dec_r` のうち，どれを定義すべきか，次の記述から決定する．

* 処理は l, r だけで足りるか．尺取の進行にともなって値が変わっていくユーザ定義補助データが必要か．
    * l, r だけで足りるのなら，条件判定 `cond` と答の更新 `proc` のみを定義すれば良い．
    * 補助データが必要なら，`cond` と `proc` に加えて，
      l, r が1増えるときに補助データを変更する `inc_l` と `inc_r` を定義する．

パターン1ならここで終了．パターン2の場合には，さらに，次を検討する．

* パターン2で補助データを使う場合，それは条件判定だけで必要か，答の計算にも必要か．
    * 条件判定でしか使わないのなら，ここで終了．
    * 答の計算にも使う場合，r が1減る際に補助データを変更する `dec_r` を定義する．
      定義が難しい場合については後述．

## テンプレート

```cpp
  // The code below is based on a template written in my web page:
  // https://yamate11.github.io/blog/posts/2026/06-30-two-pointer/

  ll N = @@@;     // typically from input
  // ...
  // ll ans = 0;  

  // changing aux data just before l is incremented
  auto inc_l = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    return;
  };

  // changing aux data just before r is incremented
  auto inc_r = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    return;
  };

  // (only for pattern2) changing aux data just after r is decremented
  // One of the following blocks is always needed for pattern 2.
#if 1
  [[maybe_unused]]
  auto dec_r = nullptr;
#else
  [[maybe_unused]]
  auto dec_r = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {
    return;
  };    
#endif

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
  run_tp_last_itvl(    N, cond, proc, inc_l, inc_r, dec_r);
  run_tp_last_itvl_ne( N, cond, proc, inc_l, inc_r, dec_r);
```

## テンプレートの説明

```cpp
  ll N = @@@;     // typically from input
  // ...
  // ll ans = 0;  
```

ここで指定した $N$ に対し，$[0, N)$ の部分区間が尺取りの対象となる．
部分区間は，この後で記述する関数群の引数 $l, r$ によって半開区間 $[l, r)$ として表現される．
後述の `inc_l`, `inc_r`, `dec_r`, `cond`, `proc` が呼び出されるときには，
$0 \leq l \leq r \leq N$ が成立する．
最後に呼び出す関数の選択によって，部分区間を空でない区間に制限することもでき，その場合には
$0 \leq l < r \leq N$ となる．

この後の関数内で値を管理するのに使用する変数なども定義する．
典型的には，答を足し込む変数 ans が必要であろう．


```cpp
  // changing aux data just before l is incremented
  auto inc_l = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    return;
  };
```

$l$ を進めるタイミングで実行すべき内容を記述した関数 `inc_l` を用意する．
なにかを数えているときに，範囲が狭まるのにともなって数が減る，などを想定している．
特になければテンプレートのまま (なにもしない) で良い．

この関数は，$l$ がインクリメントされる直前に呼び出される．
呼出時には $l < N$ であり，非空区間に限定する場合には $l < N - 1$ である．

```cpp
  // changing aux data just before r is incremented
  auto inc_r = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {  
    return;
  };
```

$r$ を進めるタイミングで実行すべき内容を記述した関数 `inc_r` を用意する．
なにかを数えているときに，範囲が広がるのにともなって数が増える，などを想定している．
特になければテンプレートのまま (なにもしない) で良い．

この関数は，$r$ がインクリメントされる直前に呼び出される．呼出時には $r < N$ である．

なお，$l$ をインクリメントした結果 $l \leq r$ や (非空の場合の) $l < r$ という制約が破れることのないように，
必要な場合には $l$ より $r$ を先にインクリメントする (当然 `inc_r` も呼ばれる) ようになっている．

`inc_l` は，1つの $l$ に対してたかだか 1 回しか呼ばれないが，
`inc_r` は (パターン2で `dec_r` が有効になっていると) 同じ $r$ に対して複数回呼ばれることがあることに注意する．

```cpp
  // (only for pattern2) changing aux data just after r is decremented
  // One of the following blocks is always needed for pattern 2.
#if 1
  [[maybe_unused]]
  auto dec_r = nullptr;
#else
  [[maybe_unused]]
  auto dec_r = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {
    return;
  };    
#endif
```

$r$ を戻すタイミングで実行すべき内容を記述した関数 `dec_r` を用意する．

これは，パターン2 (最後に成り立つものを処理) のみで意味がある．
パターン2では，おおむね，$r$ ポインタを進めていって初めて条件が成り立たなかったとき，
1つ前の $r$ の値について (答の更新などの) 処理を行うことになる．
答の更新処理でユーザ定義補助データを使うのなら，
`dec_r` を定義すると，必要があるときには関数 `proc` の呼び出し前後に，
`dec_r` / `inc_r` が呼び出され，補助データの一時的巻き戻しが行われる．
`dec_r` は `inc_r` の逆になっている必要がある．

この関数は，$r$ がデクリメントされた __直後に__ 呼び出される．呼出時には $r < N$ である．

`dec_r` の値を `nullptr` にしておけば，一時的巻き戻しは行われない．

```cpp
  // the condition
  auto cond = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> bool {  
    return @@@;
  };
```

条件が成り立つかどうか判定する関数 `cond` を用意する．
成り立てば true を，成り立たなければ false を返すように書く．

```cpp
  // updating the answer
  auto proc = [&]([[maybe_unused]] ll l, [[maybe_unused]] ll r) -> void {
    // ans += r - l;
    return;
  };
```

答の更新方法 (典型的には，変数 ans に値を足し込む) を指定する関数 `proc` を用意する．

この関数は，次のように呼び出される．

* パターン1では，各 $l$ に対して条件を成り立たせる最小の $r$ を引数として呼ばれる．
* パターン2では，各 $l$ に対して条件を成り立たせる最大の $r$ を引数として呼ばれる．

いずれも，そのような $r$ が存在しない場合には呼ばれない．
特に，パターン2では引数 r に渡される値と，最後に条件がチェックされたときの $r$
の値とは一般には異なることに注意する．

ユーザ定義補助データは，`dec_r` 関数が適切に定義されていれば $r$ と対応する値になっている．
`dec_r` の定義ができない場合には，ずれることがある．このような場合には，
cond 関数で条件が成り立つたびに，該当データを適当な場所に保管しておき，proc 関数ではそのデータを参照する
方法が考えられる．
  * データが $l$ の値に依存しないのであれば，これで問題無いはずである．
  * データが $l$ の値に依存するとしても，「最大値を求める」などで
    条件が成り立つ半開区間 $[l, r)$ の中で極大な区間だけを処理すれば十分な場合も，この方法が使える．

```cpp
  // erase except for one
  run_tp_first_itvl(   N, cond, proc, inc_l, inc_r);
  run_tp_first_itvl_ne(N, cond, proc, inc_l, inc_r);
  run_tp_last_itvl(    N, cond, proc, inc_l, inc_r, dec_r);
  run_tp_last_itvl_ne( N, cond, proc, inc_l, inc_r, dec_r);
```

上で用意した変数，関数を引数にしてライブラリ関数を呼び出すことで，尺取が実行される．
関数名は `run_tp_A_itvl[_ne]` である．

* A の first はパターン1 (最初に成り立つ r を処理)，last はパターン2 (最後に成り立つ r を処理)
  を意味する．
* `_ne` がついている関数は，非空区間を意味する．$0 \leq l < r \leq N$ の制約が課される．
  初期値としては，$l = 0, r = 1$ が与えられる．ユーザ定義補助データも，この区間に対応するものから始める必要がある
  （`inc_r(0, 0)` を呼ぶのが簡単かもしれない）．
* `_ne` がついていない関数での制約は，$0 \leq l \leq r \leq N$ である．
  たとえば $l = 2, r = 2$ と $l = 3, r = 3$ は別のものとして扱われる．

適切な1行を残し，他の3行を削除する．

## 一般形

### 概要

```cpp
template <bool last_flag, int itvl_kd = 0>
struct two_pointer {
  two_pointer(ll l_min_, ll l_max_, ll r_min_, ll r_max_) { ... }

  template<...省略...>
  void run(auto cond, auto proc, 
           inc_l_tp inc_l=tp_noop, inc_r_tp inc_r=tp_noop, dec_r_tp dec_r=nullptr) { ... }
};
```

### テンプレートパラメタ

* `last_flag`: ブール値．意味は次の通り．
    * `TP_FIRST` ... パターン1 (最初に成り立つ r を処理)
    * `TP_LAST` ... パターン2 (最後に成り立つ r を処理)
* `itvl_kd`: 整数．意味は次の通り．
    * `TP_ITVL_NONE` ... $l$，$r$ の大小関係に制限無し
    * `TP_ITVL_LE` ... $l \leq r$ に制限．
    * `TP_ITVL_LT` ... $l < r$ に制限．

### 構築子

```cpp
two_pointer(ll l_min, ll l_max, ll r_min, ll r_max)
```

$l$ と $r$ の範囲を指定する．

### run 関数

```
void run(auto cond, auto proc, auto inc_l, auto inc_r, auto dec_r)
```

テンプレートの説明を参照．`inc_l`，`inc_r`，`dec_r` は省略可能．

## 例題

<!--
### ABC032-C

[ABC032-C - 列](https://atcoder.jp/contests/abc032/tasks/abc032_c)

$K$ と列 $(S_i)$ が与えられる．$S_i \times S_{i + 1} \times \dots S_{j} \leq K$
となる $(i, j)$ について，長さ $j - i + 1$ の最大値を求める．

```cpp
```
-->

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
  auto dec_r = [&](ll, ll r) -> void { if (S[r] == '.') numDots--; };
  auto cond = [&](ll, ll) -> bool { return numDots <= K; };
  auto proc = [&](ll l, ll r) -> void { updMax(ans, r - l); };
  run_tp_last_itvl(N, cond, proc, inc_l, inc_r, dec_r);
  // proc でユーザ定義補助データ numDots を使っていないので，次の呼出でも可．
  //     run_tp_last_itvl(N, cond, proc, inc_l, inc_r);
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
  auto proc = [&](ll l, ll r) -> void { updMin(ans, f(l, r)); };
  two_pointer<TP_LAST> tp(0, lim, 0, lim);
  tp.run(cond, proc);
  cout << ans << "\n";
```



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
  run_tp_last_itvl_ne(N, cond, proc); // inc_l, inc_r は省略可能
  cout << ans << "\n";
```

<!--
### ARC022-B

[ARC022-B - 細長いお菓子](https://atcoder.jp/contests/arc022/tasks/arc022_2)

$A_l, A_{l + 1}, \dots, A_r$ に重複が無い $[l, r]$ について，$r - l + 1$ の最大値．


```cpp
```
-->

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

### 第13回日本情報オリンピック本戦 C - バームクーヘン

非負整数列 $A_0, \dots, A_{N - 1}$ ($N \geq 3$) が与えられる．
$A_{N + i} := A_i$ として，
$0 \leq a < b < c < N$ なる整数 $a, b, c$ に対する
$\min(A_a + \dots + A_{b - 1},\\; A_b + \dots + A_{c - 1},\\; A_c + \dots + A_{N + a - 1})$
の最大値を求めよ．

```cpp
  ll N; cin >> N;
  vector<ll> A(N);  REP(i, 0, N) cin >> A[i];
  
  vector<ll> S(2*N + 1);   // 2周分累積和
  REP(i, 0, 2*N) S[i + 1] = S[i] + A[i % N];

  ll z = 0;    // l, r, z が3つの分割点．
  auto balance = [&](ll l, ll r) -> void { while (S[z] - S[r] < S[l + N] - S[z]) z++; };
  auto best_rzl = [&](ll l, ll r) -> ll { return max(S[l + N] - S[z], S[z - 1] - S[r]); };

  ll ans = 0;  
  auto inc_l = [&](ll l, ll r) -> void { balance(l + 1, r); };
  auto inc_r = [&](ll l, ll r) -> void { balance(l, r + 1); };
  auto cond = [&](ll l, ll r) -> bool { return S[r] - S[l] >= best_rzl(l, r); };
  auto proc = [&](ll l, ll r) -> void {
    updMax(ans, best_rzl(l, r));
    updMax(ans, S[r - 1] - S[l]);
  };

  balance(0, 0);
  run_tp_first_itvl(N, cond, proc, inc_l, inc_r);
  cout << ans << "\n";
```

(「バームクーヘン」が見通しよく記述できて嬉しい)

2周分の累積和を $S$ とする．

2つの分割点 $l, r$ を決めた場合，$r$ と $N + l$ のほぼ中間に分割点 $z$ を置きたい．
正確には，$S[z] - S[r] \geq S[N + l] - S[z]$ が成り立つ最小の $z$ とする．
関数 `balance` がこれを実現する．
この $l, r$ に対する $[r, N + l)$ の最善の分割は，
balance の値を $z$ として，$z$ か $z - 1$ である．
分割した2部分の小さい方の値は，前者では $S[N + l] - S[z]$ で，後者では $S[z - 1] - S[r]$ で，
これらの大きい方が最善の分割値となる．関数 `best_rzl` がこれを実現する．

$l$ と $r$ で尺取をする．$l$ や $r$ を移動したら $z$ を移動する必要があるので，
`inc_l`, `inc_r` はそのように書く．引数 $l$ や $r$ には移動前の値が与えられることに注意．
$l$ に対して，$[l, r)$ の値が $[r, l + N)$ の最善分割値以上になるまで $r$ を移動すると，
この最善分割値と，その一つ前の $[l, r - 1)$ の値が，答の候補となる．

----

keywords: two pointers two-pointer technique
