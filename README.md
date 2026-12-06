# ACEケアセンター ハレマライト 公式サイト

静的HTMLサイト。GitHub Pagesで公開する。

## 公開手順（初回）
1. このフォルダの中身をすべてリポジトリのルートにアップロードする（`.nojekyll` はWebアップロードだと「This file is hidden」エラーになるが、このサイトはプレーンなHTML/CSSのみで Jekyll の影響を受けないため、飛ばしてよい）
2. Settings → Pages → Source: Deploy from a branch / Branch: main, /(root) → Save
3. Custom domain に `ace.haremind.network` を設定する
4. DNS側でホスト `ace` のCNAMEを `<ユーザー名>.github.io` に向ける（MXレコードには触らない）
5. Enforce HTTPS を有効化する

## フォーム
- `contact.html` の送信先は Formspree（フォームID: xdezodaq、法人代表アドレス宛）に設定済み

## 構成
- index.html（トップ）/ aces.html（ACEsとは）/ program.html（サポート・プログラム）/ flow.html（ご利用までの流れ）/ contact.html（お問い合わせ）/ thanks.html（送信完了・noindex）
- styles.css（全ページ共通、明朝体＋ネイビー→グリーンのグラデーション）
- sitemap.xml / robots.txt / llms.txt（AI向け要約）
