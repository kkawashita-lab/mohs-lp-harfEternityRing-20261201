# mohs-lp-harfEternityRing-20261201
mohsの20261201から開始するmakuakeのLP

## ディレクトリ運用ルール

- LPごとにディレクトリを切る（例：`/half-eternity-makuake/index.html`）。既存LPを直接書き換えず、新しいLPは新ディレクトリに複製してから改修する。
- 各LP内の画像・動画・CSS・リンクはルート相対（`/assets/…`、`/tokushoho.html`、`/privacy.html`）で書く。`assets/` は全LPで共有し、複製しない。
- ルートの `/index.html` は最新LPへの転送専用ページ（クエリ文字列・ハッシュを引き継ぐ）。計測タグ（GA4・Metaピクセル・Clarity）は入れない（PageViewの二重計上を防ぐため）。最新LPが変わったら転送先と canonical を書き換える。
- 事前集客期（LINE友だち集め）のLPは tag `prelaunch-line-20261130` で戻せる。

## 早割の残り本数の更新

`half-eternity-makuake/index.html` の3行目 `<script>const HAYAWARI_LEFT = 10;</script>` の数字を変える。0 にすると帯の「残り◯本」が「早割は完売しました」に変わる。

## FV画像（fv-main-v6）の差し替え手順

現在 `div.hero-banner` は `class="hero-banner is-hidden"` で非表示にしている。新FV画像が届いたら：

1. `/assets/fv-main-v6.webp`（1230×2186）と `/assets/fv-main-v6-750.webp`（750幅、`cwebp -q 80 -resize 750 0`）を作成して配置する。キャッシュ対策のためファイル名は必ず新しくする。
2. `half-eternity-makuake/index.html` の hero-banner 内の img の `src`・`srcset` を `fv-main-v6.webp` / `fv-main-v6-750.webp` に変え、alt を新画像の内容に合わせる。
3. 同じ img を `loading="lazy"` から `loading="eager" fetchpriority="high"` に戻す（非表示中の無駄な読み込みを避けるため lazy にしている）。
4. FVを静止画のみにする場合は `<video class="hero-video" …>` を削除する。動画を使う場合は `data-hero-src` を新しい動画に変える（hero-banner が非表示のあいだは動画を読み込まない）。
5. `is-hidden` を外して表示する。main 先頭の価格帯（`data-cta-position="fv_band"`）を残すかはFVのデザインに合わせて判断する。
