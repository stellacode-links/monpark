# もんパーク Official Site

GitHub Pages + Supabase で公開する、管理画面つきの公式サイトひな形です。

## ファイル
- `index.html` : 公開サイト
- `app.js` : 表示・管理者編集機能
- `style.css` : デザイン
- `config.js` : Supabase接続設定（公開用URLとanon/publishable keyのみ）
- `schema.sql` : DB・RLS・画像ストレージの初期設定

## 1. Supabaseを準備
1. https://supabase.com でプロジェクトを作成
2. SQL Editorで `schema.sql` の内容を実行
3. Authentication → Providers → Emailを有効化
4. Authentication → Users から管理者ユーザーを手動作成（管理者メールと強いパスワードを設定）
5. Authenticationの新規ユーザー登録（Sign ups）を無効化。公開登録を許可しないでください。
6. Project Settings → API から Project URL と anon/publishable key をコピー
7. `config.js` の `YOUR_SUPABASE_URL` と `YOUR_SUPABASE_ANON_KEY` を置き換える

**重要:** `service_role` / secret keyは絶対に `config.js` やGitHubに置かないでください。管理画面の認証にはSupabase Authを使用します。指定の `mon331` は短く推測されやすいため、実運用では長いパスワードを設定してください。

## 2. GitHub Pagesで公開
1. GitHubで新しいPublicまたはPrivateリポジトリを作成
2. このフォルダ内のファイルをリポジトリ直下にアップロード
3. Repository → Settings → Pages
4. Build and deploymentで `Deploy from a branch` を選択
5. Branch `main` / folder `/ (root)` を選択してSave
6. 数分後に表示されるPages URLを開く

## 3. 管理者ページ
公開サイト最下部の小さな「管理者」リンクからログインします。NEWS / SCHEDULE / 各施設情報 / FAQ / サイト写真を編集できます。画像はSupabase Storageに保存され、公開データはSupabase DBから全端末に配信されます。

## 注意
- 公開サイトの読み込みにはインターネット接続が必要です。
- 管理者にするユーザーだけSupabase Authで手動作成し、公開サインアップを無効にしてください。
- 画像アップロードは最大12MB、JPEG/PNG/WebP/GIFに対応しています。
- GitHub Pagesは静的ホスティングです。共有編集データ・画像・認証はSupabaseが担当します。
