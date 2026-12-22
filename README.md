# BlockForge Studio

Minecraft向けのコマンド作成・建築設計・レッドストーン回路・トラップ検索をまとめた、ブラウザで動く日本語の試作サイトです。

## ファイル

- `index.html` — サイト本体。CSSとJavaScriptを内蔵しているため、追加ファイルなしで動作します。
- `README.md` — この説明書。

## ローカルで開く

`index.html` をブラウザで開いてください。インターネット接続がなくても基本画面とエディターを利用できます。トラップ検索はYouTubeやGoogleの検索ページを開くため、インターネット接続が必要です。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリを作成します（例：`blockforge-studio`）。
2. `index.html` と `README.md` をリポジトリの一番上（ルート）にアップロードします。
3. リポジトリの **Settings → Pages** を開きます。
4. **Build and deployment** の **Deploy from a branch** を選びます。
5. Branchを `main`、フォルダーを `/ (root)` にして **Save** を押します。
6. 公開処理が終わると、同じPages画面にサイトURLが表示されます。

## 現在の機能と注意点

- 基本コマンドの簡易生成（Java版／統合版の選択欄あり）
- 建築テンプレートの簡易プレビューと手順表示
- 12×12の平面ブロック配置、JSON出力、`/setblock` コマンド出力
- レッドストーン回路の基本テンプレート
- YouTube・Web・公開設計図ファイルの検索リンク生成

これはフロントエンドの試作版です。全コマンドの網羅や全バージョンの構文保証、真の3D編集、`.schem`／`.litematic`／`.mcstructure` ファイルの生成、動画からの設計図自動変換はまだ実装されていません。生成したコマンドや設計は、使用するMinecraftのエディション・バージョンで必ず確認してください。

## ライセンス・商標

この試作コードは自由に改変して利用できます。MinecraftはMojang Studiosの商標です。本プロジェクトはMojang Studios／Microsoftの公式製品ではありません。
