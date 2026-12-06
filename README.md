# シンプルカレンダー（iPhone / Googleカレンダー連動 PWA）

## 同梱ファイル一覧（ルート直下にそのままアップロード）
- `index.html`（カレンダー本体・ダウンロードボタンなし）
- `manifest.json`（PWA設定）
- `sw.js`（Service Worker・キャッシュ管理）
- `icon.svg`（ファビコン用SVG）
- `icon-180.png`（iPhoneホーム画面用アイコン）
- `icon-192.png`（PWA標準アイコン）
- `icon-512.png`（PWA高解像度アイコン）

## GitHub Pages 公開手順
1. GitHubで新しいリポジトリを作成します（Public推奨）。
2. このZIPを解凍し、中のファイル一式をリポジトリのルート直下にアップロードしてコミットします。
3. リポジトリの **Settings** → **Pages** を開き、Source を **Deploy from a branch**、Branch を **main / (root)** にして **Save** を押します。
4. 数分後に `https://ユーザー名.github.io/リポジトリ名/` で公開されます。

## Googleカレンダー連携設定
1. Google Cloud Console で「Google Calendar API」を有効化します。
2. 「認証情報」から「OAuthクライアントID（ウェブアプリケーション）」を作成し、「承認済みのJavaScript生成元」に `https://ユーザー名.github.io` を登録します。
3. iPhoneのSafariで公開URLを開き、右下の歯車（設定）にクライアントIDを貼り付けて連携します。

## iPhoneホーム画面への追加
1. Safariで公開URLを開きます。
2. 画面下部の共有ボタン（□↑）→「ホーム画面に追加」をタップします。
