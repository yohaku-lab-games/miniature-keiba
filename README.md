# ミニチュア競馬 — 芝 2,400m（公開用パッケージ）

4頭のミニ馬（ミルクティー・マロン・チョコ・ユキ）で芝2,400mを走る3Dブラウザゲームの静的公開パッケージです。サーバー不要・ログイン不要でそのまま公開できます。

## 同梱ファイル
- `index.html` — ゲーム本体（画像すべて内蔵済み・OGP／Xカード設定済み）
- `ogp.png` — 1200×630 OGPサムネイル画像
- `manifest.json` — モバイル向けWebアプリマニフェスト
- `.nojekyll` — GitHub Pages静的配信用ファイル

## 公開手順（GitHub Pages・無料）
1. GitHubで公開リポジトリを作成（例: `miniature-keiba`）
2. このフォルダの中身（`index.html`, `ogp.png`, `manifest.json`, `.nojekyll`, `README.md`）をリポジトリ直下に配置してプッシュ
3. `Settings` → `Pages` → Source を `Deploy from a branch`、Branch を `main` / `/ (root)` にして `Save`
4. 数十秒後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます

※ 公開後、XカードでOGP画像が出ない場合は `index.html` の `og:image` / `twitter:image` を絶対URL（`https://<ユーザー名>.github.io/<リポジトリ名>/ogp.png`）に変更すると確実に表示されます。

## ドラッグ＆ドロップで即公開したい場合
- **Netlify Drop** や **Cloudflare Pages** にこのフォルダをそのままアップロードすれば数秒で公開URLが発行されます。
