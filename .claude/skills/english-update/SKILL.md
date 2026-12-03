---
name: english-update
description: 瀬尾研HPの日本語版に加えた未コミットの変更を git diff から読み取り，同等の更新を英語版（en/）に反映する．アップロード前の最終確認を兼ね，日本語版の差分に変な点があれば指摘する（修正はしない）．英語版は既存の英語エントリの書式に揃える．Triggers：英語版に反映，英語版も更新，日本語版を更新した，english update
---

# 日本語版の更新を英語版に反映

ユーザーが日本語版（ルート直下）を手で編集した後，その差分を英語版（`en/`）に移す作業．
この作業はアップロード前の最終確認を兼ねる．
日本語版の差分に変な点があればユーザーに指摘するが，日本語版は編集しない．

編集は Read / Edit ツールで行う．コミットはユーザーが指示した場合のみ．

## 手順

1. `git status --short` と `git diff HEAD` で日本語版の差分を読む．差分がなければ，対象のコミット範囲をユーザーに確認する．
2. 差分を下記「日本語版の確認」の観点で点検する．
3. 差分のあるファイルを英語版と対応させる．対応はファイル名が同じ `en/` 配下のファイル（例：`paper.html` ⇄ `en/paper.html`）．`assets/`，`img/`，`pdf/`，`traffic-flow-demo/` は日英共通なので対象外．
4. 差分の各hunkを下記「反映の判断」で分類する．
5. 英語版の該当箇所と周辺の既存エントリを Read で読み，その書式に揃えて Edit する．
6. 下記「報告」の内容を返す．

## 日本語版の確認

日本語版の差分はアップロード前の最終確認として読む．
次のような点を見つけたら報告に書く．
日本語版は直さない．

- リンクの誤り：二重URL（例：`http://dx.doi.org/https://doi.org/...`），同じ論文でニュースと論文リストのリンク先が違う，など．
- 日付・年の誤り：ニュースの日付が `YYYY-MM-DD` でない，新しい順に並んでいない，`news-list` と `news-details` の振り分けが今日から365日の境界と合わない，など．
- 誤字・脱字，表記揺れ．
- `rel="noopener"` の欠落：他の項目にはあるのに新しい項目にない場合．
- CLAUDE.mdの設計原則違反：新規class，`style` 属性，ラッパー `<div>` など．

## 反映の判断

- **内容の追加・変更**：英訳して英語版の同じ位置に入れる．ニュースや論文リストは新しい順なので先頭側に入る．
- **日本語の体裁だけの修正**：全角と半角の間のスペース，句読点などの修正は英語版に反映しない．英語版に同じ問題があるときだけ直す．
- **日本語媒体の論文・記事**：土木学会論文集，交通工学論文集，オペレーションズ・リサーチ誌などの日本語媒体の項目は，過去の実例では英語版に載せていない．追加しない．判断に迷う項目はユーザーに確認する．
- **メンバー異動**：`member-update` スキルの文言・書式に従う．
- **ニュースの365日境界**：日本語版で `news-list` から `news-details` へ項目を移していれば，英語版でも同じ項目を移す．

## 英語版の書式

日本語版のHTMLは他所からの貼り付けで書式が崩れていることがある．英語版は日本語版を写さず，英語版の既存エントリに揃える．

- 連続スペースと `&nbsp;` は入れない．
- 外部リンクには `target="_blank" rel="noopener"` を付ける．
- DOIリンクは `https://doi.org/<DOI>` の形にする．
- 誌名は英語版の慣例どおり正式名で書く（例：日本語版の「International Journal of ITS Research」は「International Journal of Intelligent Transportation Systems Research」）．
- 巻号・年・著者などの書誌情報は日本語版の値をそのまま使う．推測で補わない．

論文リスト（`en/paper.html`）の書式．研究室メンバーの著者名だけ `<u>` で囲む．

```html
<div class="pub">
  <div class="pub-year">2027</div>
  <div class="pub-main"><u>Seo, T.</u>, Kusakabe, T., and Oguchi, T. <a href="https://doi.org/10.1007/s13177-026-00734-6" target="_blank" rel="noopener">Estimation of jam density and ...</a>. <i>International Journal of Intelligent Transportation Systems Research</i>, Vol. 25, No. 12, 2027. <a href="https://toruseo.jp/paper/seo2026jamdensity_ijit.pdf" target="_blank" rel="noopener">[PDF]</a></div>
</div>
```

ニュース（`en/index.html`）の文言は過去の実例に揃える．

| 事象 | 日本語 | 英語 |
| --- | --- | --- |
| 論文掲載 | 〈リンク〉Xの論文〈/リンク〉がInternational Journal of ITS Researchに掲載 | 〈リンク〉Our paper on X〈/リンク〉 has been published in International Journal of Intelligent Transportation Systems Research |
| 成果公開 | 〈リンク〉iTICプローブカーデータの可視化Web GIS〈/リンク〉を公開 | 〈リンク〉Web GIS for visualizing iTIC probe vehicle data〈/リンク〉 has been published |
| 受賞 | 瀬尾亨准教授がSpringer NatureからX AwardとY Awardを受賞 | Assoc. Prof. Toru Seo has received X Award and Y Award from Springer Nature |
| HP更新 | 研究室HPをリニューアル | The lab webpage has been renewed |
| URL変更 | https://toruseo.jp/lab/ にアドレス移転 | The URL has been changed to https://toruseo.jp/lab/ |

## 報告

- 英語版に反映した変更と，反映しなかった変更（理由付き）を分けて書く．
- 「日本語版の確認」で見つけた点を書く．英語版にはその点を直した形で入れる．
- 日本語版から値を写しただけで確認していない書誌情報があれば，その旨を書く．
