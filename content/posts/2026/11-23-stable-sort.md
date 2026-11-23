---
author: "yamate11"
title: "sort() と stable_sort()"
date: "2026-11-23T10:40:29+09:00"
# date_init: "2026-11-23"
tags: []
# categories: ["topic"]
# categories: ["solution"]
# summary: "要約を書いておく．ここには問題タイトル等は不要" 
---

C++ の std::sort() は stable ではない．

サイズ N の vector<ll> A に，値 0 と 1 をランダムに入れて，comp(i, j) := A[i] < A[j] とした comp を用いて
ソートしてみた．
N = 16 では stable なソートをするようだが，N = 32 では stable ではなかった．
`O0` でも `O2` でも同じようである．

当然，std::stable_sort() は，stable である．

性能は，だいたい 2 倍くらい違うようである．上記の内容のコードで，$N = 2^{20}$ のとき，
std::sort は 200ms くらい．std::stable_sort は 400ms くらい．
$N = 2^{18}$ だとどちらも 10 ms 以下で，気にするほどの違いではないようだ．