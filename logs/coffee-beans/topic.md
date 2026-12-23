---
title: コーヒー豆の記録
slug: coffee-beans
kind: logtopic
created: 2026-07-29
tags: [log/coffee]
image_visibility: public
fields:
  - { key: roaster, label: 焙煎所/ブランド, type: text, required: true }
  - { key: origin, label: 産地, type: text }
  - { key: process, label: 精製, type: enum, options: [washed, natural, honey, anaerobic, その他] }
  - { key: roast, label: 焙煎度, type: enum, options: [light, medium, medium-dark, dark] }
  - { key: rating, label: 評価, type: rating, required: true }
  - { key: price, label: 価格, type: number, unit: 円 }
  - { key: flavor, label: フレーバー, type: tags }
  - { key: rebuy, label: また買う, type: bool }
  - { key: liked_by, label: 気に入った人, type: enum, options: [自分, 奥さん, ふたりとも, なし] }
  - { key: tasted_on, label: 飲んだ日, type: date }
display:
  subtitle: roaster
  badge: rating
  card_fields: [origin, roast, flavor]
  sort: { by: tasted_on, order: desc }
  filters: [liked_by, process, roast, rating]
---

コーヒー豆を買うたびに記録する。産地・精製・焙煎度と、実際に淹れて飲んだ評価・所感を残して、次に買う豆選びの参考にする。

## 毎回書く「設計上の味わい」

記録には必ず `## 設計上の味わい` の節を置く（`## 解説` の直前）。**袋から読める情報だけを根拠に、その豆が出すはずの味を軸ごとに書き、実際に飲んだ印象を隣に並べて差分を明示する。**

貯めるだけでは「飲んだ」で終わる。**先に期待値を書いておくと、1杯ごとに答え合わせが起きる**——そして外したときに、豆のせいなのか淹れ方のせいなのかを切り分ける出発点になる。

- **軸は固定する**——**香り / 甘味 / 苦味 / コク（ボディ）/ 酸味 / 余韻** の6つ。軸を毎回変えると豆どうしを比べられなくなる（`writings/rubric.md` を固定しているのと同じ理由）
- **設計側は根拠を持って書く**。配合の並び順（＝比率の多い順）、焙煎度、銘柄名の規約、メーカーの商品説明、味覚チャート。推測なら「推定」と明示する
- **後から辻褄を合わせない。** 飲んだ印象に寄せて設計側を書き換えたら、この節は何の情報も持たなくなる
- **「次回探すもの」を3つまで**で締める。次に淹れるときの観察リストになる
- 味の語彙は**量ではなく質で書く**。「苦い」ではなく「カカオの苦味／焦げの苦味」、「コクがある」ではなく「厚い／なめらか」

## 記録のコツ

- 豆の袋を1枚撮る（産地・精製・焙煎度がラベル代わりになる）
- **1杯を熱いうち・ぬるく・冷め際の3回に分けて評価する**。熱いうちは苦味とボディしか見えず、酸味と甘みは冷める過程で立ってくるので、熱いうちの判定だけだと毎回ボディ寄りに偏る
- 淹れ方はできるだけ固定して評価する（比較の前提を揃えるため）
- 「また買う」を必ず付ける。あとで見返すとき一番効く
- 「気に入った人」も付ける。自分の評価と家族の評価はよくズレるので、**自分が無個性と思った豆を奥さんが気に入っている**ようなことが起きる。買い直すときはこちらが効く
