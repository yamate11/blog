---
author: "yamate11"
title: "PDF"
date: "2026-12-10T10:52:49+09:00"
# date_init: "2026-12-10"
tags: []
categories: ["tech-memo"]
summary: "PDF関係のメモ"
---

## 使っているツールのマニュアル

* [qpdf](https://qpdf.readthedocs.io/en/stable/)
* [pdf-bookmark](https://pypi.org/project/pdf-bookmark/)


## 結合

```text
qpdf base.pdf --pages in1.pdf in2.pdf ... -- out.pdf
qpdf --empty  --pages in1.pdf in2.pdf ... -- out.pdf
```

生成されるファイルのプロパティはここから取られる．in1.pdf と同じ物を指定しても良い．
2行目のように `--empty` を指定しても良い．

## ページ抽出

```
qpdf file.pdf --pages file.pdf 1,5,12-15 -- out.pdf
```

file.pdf を 2回指定する必要があることに注意．最初は生成されるファイルのプロパティを得るファイルとして，
2回目はページを抽出するファイルとして．

## 回転

```text
qpdf in.pdf out.pdf --rotate=+90:2,4,6 --rotate=-90:7-8 --rotate=+180:12
```

回転方向の「`+`」は時計回り，「`-`」は反時計回り．

## bookmark

aka しおり, outline, 目次, toc

```text
pdf-bookmark -p in.pdf -b bookmark.bmk -o out.pdf
```

bookmrk.bmk の例

```text
第1章 はじめに....1
第2章 本題....2
  2.1 なになに....2
  2.2 それそれ....3
    2.2.1 ふむふむ....5
第3章 おわりに....6
```


