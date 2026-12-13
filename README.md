# LinkRelay

Google ログインと Cloud Firestore によるリアルタイム同期に対応した、単一 HTML 構成のミニマルなブックマーク管理ツールです。

デプロイURL: https://dddd145.github.io/linkfolder/

## 主な機能

- **クラウド同期＆オフラインフォールバック**
  - Google アカウントでログインすると、`users/{uid}` ドキュメント経由でフォルダとリンクを Cloud Firestore に保存・リアルタイム同期
  - 未ログイン時はブラウザの `localStorage` に保存
- **入力の手間を減らす URL 処理**
  - `http://` / `https://` が省略された入力に自動で `https://` を付与し、`URL` オブジェクトで正規化
  - URL のパスやホスト名からノイズ（`www`、`google`、拡張子、TLD など）を取り除いてリンク名を自動生成
- **整理・並び替え**
  - フォルダの作成・絞り込み・削除（フォルダ削除時は所属リンクを未分類へ移動）
  - 「追加順（新しい順／古い順）」「直近使用順」「使用回数順」「名前順」の並び替えに対応
- **シングルファイル構成**
  - ビルドツールや外部フレームワークを使わず、HTML / CSS / Vanilla JS（ES Modules）のみで実装

## 技術スタック

- **Frontend**: HTML5, CSS3, JavaScript (ES Modules)
- **Auth & Database**: Firebase Authentication (Google), Cloud Firestore
- **Hosting**: GitHub Pages

## セルフホスト・ローカル開発手順

1. 本リポジトリの HTML ファイルを配置します。
2. Firebase Console でプロジェクトを作成し、以下を有効化します。
   - **Authentication** → Sign-in method で **Google** を有効化
   - **Authentication** → Settings → Authorized domains に利用するドメイン（例: `localhost`、`127.0.0.1`、`dddd145.github.io`）を追加
   - **Firestore Database** を作成し、認証済みユーザー（`request.auth.uid == userId`）のみ読み書きできるセキュリティルールを設定
3. HTML 内の `firebaseConfig` を自分の Firebase プロジェクトの設定値に書き換えます。
4. ローカルサーバー（VS Code Live Server や `python -m http.server 8000` など）経由でブラウザから開きます。