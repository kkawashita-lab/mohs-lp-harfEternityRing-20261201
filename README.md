# mohs-lp-harfEternityRing-20261201
mohsの20261201から開始するmakuakeのLP

## ディレクトリ運用ルール

- LPごとにディレクトリを切る（例：`/half-eternity-makuake/index.html`）。既存LPを直接書き換えず、新しいLPは新ディレクトリに複製してから改修する。
- 各LP内の画像・動画・CSS・リンクはルート相対（`/assets/…`、`/tokushoho.html`、`/privacy.html`）で書く。`assets/` は全LPで共有し、複製しない。
- ルートの `/index.html` は最新LPへの転送専用ページ（クエリ文字列・ハッシュを引き継ぐ）。計測タグ（GA4・Metaピクセル・Clarity）は入れない（PageViewの二重計上を防ぐため）。最新LPが変わったら転送先と canonical を書き換える。
- 事前集客期（LINE友だち集め）のLPは tag `prelaunch-line-20261130` で戻せる。

## 早割の残り本数の更新

`half-eternity-makuake/index.html` の3行目 `<script>const HAYAWARI_LEFT = 10;</script>` の数字を変える。画面下の追従バーの「残り◯本」に反映され、0 にすると「Makuakeで購入する」に変わる。CTA帯の画像（`sale-cta-v2.webp`）にある「限定10点」は画像内の文字なので、変える場合は画像を作り直す。

## FV・CTA画像の差し替え手順

- 本番の静的ファイルは4時間キャッシュされるため、差し替え時はファイル名を必ず新しくする（例：`fv-main-v7`、`sale-cta-v3`）。
- 画像は 1230px 版と 750px 版（`cwebp -q 80 -resize 750 0`）の両方を作り、`srcset` も合わせて書き換える。
- FV動画は `ffmpeg -i 元.mp4 -c:v libx264 -crf 26 -preset slow -pix_fmt yuv420p -an -movflags +faststart fv-main-vN.mp4` で変換し、1コマ目を下敷き画像（`fv-main-vN.webp` / `-750.webp`）にする。
- CTAボタン画像は `makuake-btn.webp`（936×128）/ `makuake-btn-468.webp`。位置は CSS の `.hero-banner .buy-cta{top:…cqw}` と `.sale-banner .buy-cta{top:…cqw}` で、値は「画像上のボタン上端px ÷ 1230 × 100」。
