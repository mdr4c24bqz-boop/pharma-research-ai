薬学リサーチAI v9.9：本人専用API・外部送信低減版
====================================================
重要：このZIPにパスワードやAPIキーは入っていません。
まだGitHubへ更新していない段階では、現在のアプリは変更されません。

主な変更
1. Cloudflare APIへの /health 以外の全HTTPリクエストに本人専用キーが必要。
   /jobs, /jobs/:id, /watch/*, /pubmed/search, 旧翻訳エンドポイントも保護。
2. MyMemoryへの新規翻訳送信を停止。Geminiのみを使用。
3. 一般の全文分析もEurope PMCの公開XML内でCC BY/CC0を明示確認した本文だけをAIへ送信。
   それ以外は取得可能なAbstractで代替。
4. 利用許諾を個別確認できない手動PDF/TXT本文のAI送信は停止。
5. 毎朝のウォッチとプッシュ通知、Queue/D1/Cronの構造は維持。

作業前：今のGitHubのコミットを控え、復元できるようにしてください。
Cloudflare Secretを事前に作る：
  Worker pharma-ai-api → Settings → Variables and Secrets → Add
  Type: Secret
  Name: PRIVATE_API_TOKEN
  Value: 32文字以上の強力なランダムな英数字（推奨40～64文字）
  Secretはユーザー自身で生成し、ChatGPTやGitHubに貼り付けないでください。
  ※入力値は後でアプリの初回接続時に手入力するので、パスワード管理アプリで保管してください。
  ※既存のVAPID_PRIVATE_KEY / GEMINI_API_KEY / D1 / Queue / Cronは変えないでください。

GitHubにアップロード：
  ZIPの src/index.js → GitHubの src/index.js
  ZIPの index.html → GitHubのルート index.html
  その他の既存5ファイルとwrangler.jsoncは変更不要。
  Cloudflareの自動デプロイ完了を確認。

Worker状態確認（非機密のためログイン不要）：
  https://pharma-ai-api.zv2kbz46nh.workers.dev/health
  version: research-assistant-v9-9-private-api-20261119

アプリにアクセス：
  https://mdr4c24bqz-boop.github.io/pharma-research-ai/
  アプリで初回の検索/通知更新を行うと本人専用APIキーを聞かれます。
  Cloudflare Secretと同じ文字列を入力します。
  入力値はSafari/ホーム画面アプリのlocalStorageに保存されます。
  別端末では改めて入力が必要です。
  キーを変更した場合は画面下部「本人専用キーを再入力する」を使ってください。

制限・注意：
* GitHub PagesそのものとGitHubのPublicリポジトリは公開のままです。
  APIで保存・返却するデータのみ保護します。ページのJSは誰でも閲覧できます。
* ブラウザ保存の鍵は、端末を共有した人や同一オリジンの悪意あるコードに盗まれる可能性があります。
  iPhoneの端末ロック、GitHubアカウントの2FAを推奨します。
* 既存の分析履歴の公開を防ぐには、鍵を追加したWorkerへ正常デプロイされたことを確認してください。
* Geminiに送信されるデータは依然として外部サーバーへ送信されます。
  無料枠や契約条件、データ処理条件をGoogleで確認してください。
* 自動的なライセンス判定は法的な適法性を保証しません。
  Abstractにも権利/利用条件があり得ます。無断転載・再配布はしないでください。
* MyMemory停止によりGeminiの利用上限に達した場合、翻訳できないことがあります。
* アプリのプッシュ通知の配信先URLは引き続きGitHub Pagesの公開URLです。
  通知の表示/ロック画面で本文のタイトルが見えることがあります。
* Cloudflare Secretを忘れたらリセットが必要です。認証情報をGitHubにアップロードしないでください。

基本検証：
 - /healthは動作、他のAPIは未認証で401を返す
 - 本人専用キー入力後に /watch/topics と /jobs を利用できる
 - 日本語訳・論文検索・注目論文・Push通知の実機動作を確認
