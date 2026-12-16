---
author: "yamate11"
title: "C++ メモ"
date: "2026-12-16T10:29:02+09:00"
# date_init: "2026-12-16"
tags: []
categories: ["tech-memo"]
summary: "C++関係のメモ"
---

## 参照 (左辺値，右辺値，const, ....)

表現は型と value category の両方に注意を払う必要がある．

#### value category

* lvalue: identityを持ち，通常は再利用されるオブジェクト    (Left)
* xvalue: 既存オブジェクトだが，使い捨て扱いされる  (eXpiring)
* prvalue: 新しく作られた値  (Pure Right)

なお，関数呼出の結果については，戻り値型と 1対1 に対応する．

```cpp
T t;
T f();
T& g();
T&& h();

T{}      // prvalue
t        // lvalue
move(t)  // xvalue
f()      // prvalue
g()      // lvalue
h()      // xvalue
```

const / 非const はまた別の観点である．

```cpp
const T t;
t           // const lvalue
move(t)     // const xvalue
```

### 参照の初期化

```text
    初期化式              作られるもの           expr の value category
(1)       T&  a = expr;   lvalue 参照            非const lvalue
(2) const T&  a = expr;   const lvalue 参照      lvalue / xvalue / prvalue
(3)       T&& a = expr;   rvalue 参照            非const xvalue / prvalue
(4) const T&& a = expr;   const rvalue 参照      xvalue / prvalue
```

(1) では，右辺には lvalue を置かねばならず，それは const であってはいけない．

```cpp
T x{10};
const T y{30};
T foo() { ... }

T& a = T{40};   // エラー．prvalue
T& b = foo();   // エラー．prvalue  
T& c = x;       // OK
T& d = y;       // エラー．const lvalue
T& e = move(x); // エラー．xvalue
```

(2) const がつくと話が変わって，ほぼなんでも参照できる．
xvalue / prvalue の場合には，一時オブジェクトの寿命が，変数の有効範囲まで延長される．

```cpp
const T& b = foo();    // b は foo が作成した return object を参照する．
                       // b が生きている間 return object も存在する．
b.data = 50;           // エラー．b は const
const T& a = T{40};    // 上の b と同様の事情
const T& c = x;        // OK．
c.data = 50;           // エラー．c は const
x.data = 50;           // OK．
const T& d = y;        // OK．
const T& e = move{x};  // OK だが，あまり使い途はない．
```

(3) prvalue を，変更可能に参照したいときには，この右辺値参照が使える．

```cpp
T&& b = foo();         // (2) の b と同様だが，変更可能．
b.data = 50;           // OK．
```

(4)の const rvalue 参照は，あまり使い途が無い．

## 関数の return での注意

関数 `f` の復帰値型が `T` であるとする．
`f` のコード中で，`T` 型の変数 `t` を作成し，これを返すことが多いが，その場合には，
最後は `return t;` と記述して良い．

* NRVO (named return value optimization) が働くときには，copy も move も行われない．
* 働かないときでも，copy でなく move が選択される．

ただし，この `t` は，ローカル変数でなければならない．構造化束縛は対象外である

```cpp
T f() {
  ...
  auto&& [t, s] = g();   // g の復帰値型は pair<T, S>
  ...
  return t;    // コピー発生．t はローカル変数ではない．
}
```

上のコードでは，復帰値を作成する際に，`T(const T&)` が呼ばれてしまう．
最後の行は `return move(t);` とすべきである．

なお，下のように return のオペランドで一時オブジェクトを作る場合には，復帰値はそれ自体になるので問題無い:

```cpp
  return T();
```




また，呼び出し側の `T t = f();` というコードでは，
変数 `t` は，関数 `f` の復帰値で直接構築されるので，そこでは copy や move は発生しない．







## 構造化束縛の考え方

expr の型を T として，構造化束縛がサポートされているとする．たとえば `T = pair<int, int>`．

```cpp
      auto   [a, b] = expr;
      auto&  [a, b] = expr;
const auto   [a, b] = expr;
const auto&  [a, b] = expr;
      auto&& [a, b] = expr;
```

などがあるが，これらは，

```cpp
(const や & などが同じ T の指定) tmp = expr;
```

とした後に，`tmp.first` や `tmp.second` が `a` や `b` で書ける，と思えば良い．

たとえば

```cpp
const auto& [a, b] = expr;
foo(a);
```

ならば

```cpp
const pair<int, int>& tmp = expr;
foo(tmp.first);
```

といった具合．したがってたとえば `bar()` が `pair<int, int>` を返す場合，

```cpp
pair<int, int> bar() { ... }
auto& [a, b] = bar();   // エラー
auto&& [a, b] = bar();  // OK
```

となる．`T&` は右辺値を束縛できない．

## 複数個の参照の初期化条件分岐

a, b を T 型とする．
COND が成り立つとき，r1, r2 を a, b への参照，そうでないとき b, a への参照としたい．

```cpp
T& r1 = COND ? a : b;
T& r2 = COND ? b : a;
```

と書いたりするが，下でも良い．

```cpp
auto [r1, r2] = COND ? tie(a, b) : tie(b, a)
```

`tie(a, b)` の復帰値型は `tuple<T&, T&>` であることに注意．