---
author: "yamate11"
title: "flat unordered map ライブラリ"
date: "2026-12-20T11:32:04+09:00"
# date_init: "2026-12-20"
tags: []
categories: ["topic"]
# categories: ["solution"]
# summary: "要約を書いておく．ここには問題タイトル等は不要" 
---

簡易的な flat unordered map のライブラリ

## 使用法

```cpp
flat_umap<ll, ll> mp(10000);          // 10000個程度までの要素を格納する．
mp[5] = 3;                            // operator []
auto it = mp.find(10);                // find
auto [it, b] = mp.try_emplace(1, 20); // try_emplace
mp.erase(it);                         // erase.  iterator を指定．返却値型は void
int rc = mp.erase(10);                // erase.  T (値の型) を指定．
int n = ssize(mp);                    // ssize
bool b = mp.empty();                  // empty
bool b = mp.contains();               // contains
for (auto [k, v] : mp) ...            // range-for.  v はコピー
for (auto&& [k, v] : mp) ...          // range-for.  v は格納されている値の参照
```

## 詳細

### テンプレートパラメタ

* Key ... キーの型 (省略不可)
* T ... 値の型 (省略不可)
* Hash ... ハッシュ関数を定義する構造体．デフォルトは，unordered_map ライブラリで指定されている `safe_custom_hash<Key>`．

### 構築子

```cpp
flat_umap(ll exp_size, double cap_coeff = 2.0)
```

内部で持つデータのサイズを，`exp_size * cap_coeff` 以上で最小の 2 の冪とする．
`exp_size` は省略不可．
__構築子で宣言したサイズは変わらない．つまり rehash されない．__

現在の実装では，`cap := bit_ceil(max(2, exp_size * cap_coeff))` 個の
`pair<Key, optional<T>>` のオブジェクトが作成される．
たとえば，exp_size が $2^{18}$，Key と T が ll だったら，
$2^{18} \times 2 \times (8 + 16)$ バイト程度が使用される．

最悪の場合，たくさん削除があったとしても，cap 回の挿入が行われると容量が一杯でエラーになる．
(可能な場合再利用するが，常に可能とは限らない)

### erase

`erase(iterator it)` は，__値を返さない__．
「消した値の次を指すiterator」を返したいときには `erase_with_return(it)` を使う．

`erase(const Key& k)` は，unordered_map と同じで，消した要素の数 (0/1) を返す．

### operator [], find, try_emplace, ssize, empty, contains, range-for

基本的な使い方しかしなければ，unordered_map と同じ．

### その他

begin() は，端から空いていないところを探すので，$O(1)$ ではない．
空の時が最悪で，cap 個を探す．
