# mohs-lp-harfEternityRing-20261201
mohsの20261201から開始するmakuakeのLP

## ディレクトリ運用ルール

- LPごとにディレクトリを切る（例：`/half-eternity-makuake/index.html`）。既存LPを直接書き換えず、新しいLPは新ディレクトリに複製してから改修する。
- 各LP内の画像・動画・CSS・リンクはルート相対（`/assets/…`、`/tokushoho.html`、`/privacy.html`）で書く。`assets/` は全LPで共有し、複製しない。
- ルートの `/index.html` は最新LPへの転送専用ページ（クエリ文字列・ハッシュを引き継ぐ）。計測タグ（GA4・Metaピクセル・Clarity）は入れない（PageViewの二重計上を防ぐため）。最新LPが変わったら転送先と canonical を書き換える。
- 事前集客期（LINE友だち集め）のLPは tag `prelaunch-line-20261130` で戻せる。

## 早割の残り本数

CTA帯の画像（`sale-cta-v2.webp`）にある「限定10点」は画像内の文字なので、変える場合は画像を作り直す。

## FV・CTA画像の差し替え手順

- 本番の静的ファイルは4時間キャッシュされるため、差し替え時はファイル名を必ず新しくする（例：`fv-main-v7`、`sale-cta-v3`）。
- 画像は 1230px 版と 750px 版（`cwebp -q 80 -resize 750 0`）の両方を作り、`srcset` も合わせて書き換える。
- FV動画は `ffmpeg -i 元.mp4 -c:v libx264 -crf 26 -preset slow -pix_fmt yuv420p -an -movflags +faststart fv-main-vN.mp4` で変換し、1コマ目を下敷き画像（`fv-main-vN.webp` / `-750.webp`）にする。
- CTAボタン画像は `makuake-btn-v2.webp`（936×128、「購入ページへ」）/ `makuake-btn-v2-468.webp`。FVのボタンだけ幅90%・高さ15cqwに広げ、上下の余白はボタン画像の地色 `#d4af6a` で塗っているので、画像を差し替えるときは地色も合わせる。位置は CSS の `.hero-banner .buy-cta{top:…cqw}` と `.sale-banner .buy-cta{top:…cqw}` で、値は「画像上のボタン上端px ÷ 1230 × 100」。
- 右端の追従ボタン（`.buy-float`）のロゴは `makuake-mark.webp` / `makuake-wordmark.webp`（CTAボタン画像から切り出し）。背景色 `#d4af6a`・文字色 `#fbf7f0` はCTAボタン画像の色。
