# 3段の鏡餅「Happy New Year!」シェア型デジタルカード Webアプリ

URLに送り主の名前を含めて共有でき、**鏡餅をタップすると一番上のもちが膨らんで「Happy New Year!」と紙吹雪が表示され、さらに自分の名前入りURLを作成してLINE等でシェアできる**単一ファイル完結型のWebアプリです。

## ファイル構成

- `index.html`：HTML / CSS / JavaScript / SVG がすべて1ファイルにまとまったWebアプリ本体
- `.nojekyll`：GitHub Pages での Jekyll 処理をスキップするための設定ファイル
- `.github/workflows/deploy-pages.yml`：GitHub Actions による GitHub Pages 自動デプロイ設定

## 主な機能

1. **URLから送り主名を表示**
   - `?name=あつし`（推奨）、`#name=あつし`、または明示プレフィックス付きパス `/from/あつし`（`/x18a/あつし` も互換対応）に対応。
   - GitHub Pages 等のサブディレクトリ（例：`https://<user>.github.io/<repo>/`）に公開しても、リポジトリ名やフォルダ名が送り主名として誤認識されません。
   - 「**あつし** さんから新年のサプライズが届きました 🎍」のように表示されます。
2. **タップで開始する鏡餅アニメーション**
   - 初期画面では「👇 鏡餅をタップしてね」と誘導表示。
   - 鏡餅をタップすると、一番上のもちがぷるぷる揺れて大きく膨らみ、**「Happy New Year!」** と紙吹雪・和風効果音（オン/オフ切替可）が再生されます。
   - `?autoplay=1` を付けると自動再生モードになります。
3. **自分の名前入りURLの作成＆シェア機能**
   - アニメーション後に「あなたの名前でカードを作って送ろう！」パネルが表示されます。
   - 名前を入力して **作成** を押すと専用URLが生成され、**URLコピー / LINEで送る / スマホ標準シェア / プレビュー確認** ができます。

---

## GitHub Pages への公開手順

このリポジトリには `.nojekyll` と `.github/workflows/deploy-pages.yml` が含まれているため、GitHub にプッシュするだけで自動公開できます。

1. GitHub で新しいリポジトリ（例：`kagamimochi-newyear`）を作成し、このフォルダの中身を `main` ブランチにプッシュします。
2. GitHub リポジトリの **Settings → Pages** を開き、**Build and deployment → Source** で **「GitHub Actions」** を選択します。
3. Actions タブの **Deploy to GitHub Pages** が完了すると、`https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます。
4. 動作確認の例：
   - 名前なし：`https://<ユーザー名>.github.io/<リポジトリ名>/`
   - 名前あり：`https://<ユーザー名>.github.io/<リポジトリ名>/?name=あつし`

---

## Google サイトでの表示方法

### パターンA：外部ホスティング（GitHub Pages 等）＋ Google サイトに「URL埋め込み」（一番おすすめ）

URLの `?name=あつし` パラメータをそのまま活かしてシェアしたい場合は、この方法が最もスムーズです。

1. `index.html` を **GitHub Pages / Cloudflare Pages / Netlify / Vercel** などの無料静的ホスティングに公開します（例：`https://yourname.github.io/kagamimochi/`）。
2. Google サイトの編集画面で **「挿入」→「埋め込む」→「URLを指定」** を選び、公開URLを貼り付けます。
3. 埋め込み枠の高さを 650〜760px 程度に調整して公開します。
   - シェアされた相手がリンクを開くと、URLの `?name=〇〇` がそのままカードに反映されます。

### パターンB：Google サイトの「埋め込みコード」に直接貼り付ける

1. `index.html` の先頭付近にある `SHARE_BASE_URL` に、シェア先としたいURL（パターンAで公開したURLなど）を設定します。
   ```js
   const SHARE_BASE_URL = "https://yourname.github.io/kagamimochi/";
   ```
   ※Google サイトの「埋め込みコード」はサンドボックス内（`googleusercontent.com`）で動作するため、空のままだとGoogleサイト自身のURLを取得できず、シェアURLの基準になりません。
2. Google サイトの編集画面で **「挿入」→「埋め込む」→「埋め込みコード」** に `index.html` の中身を貼り付けて挿入します。
