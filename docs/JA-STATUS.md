# 日本語改良版の作業記録 2026-12-17

上流 stroexd/hs-deck-tracker-android の 05a5fe31877c7b738826bdb508519f0f7aa178e9（1.5.0）から分岐。GPL v3 と上流の著作権表示を維持。改修は feature/ja。GitHub に getousugu/hs-deck-tracker-android を正式フォーク。上流の履歴71件を取得。実機・エミュレーター・Actionsでの検証は未実施。

## 比較と確認状況

|対象|上流|今回の変更と確認範囲|
|---|---|---|
|画面・ナビゲーション|Compose。デッキ、環境、カード、コレクション、統計、設定、トラッカー等|レイアウト変更なし。翻訳可能な506項目の日本語を追加。書式指定子を照合し aapt2 compile 成功。文字切れ、直書き、通知の表示は未確認|
|カード・画像・検索|Remote.kt は言語別 cards.collectible.json と render URL、言語共通のアートを使用|jaJP の既存経路を使用。日本語の濁点・半濁点と幅を正規化。実際の画像配信・キャッシュ未確認|
|対戦・オーバーレイ|英語等の ML Kit とロシア語の PaddleOCR|jaJP で同梱日本語モデルを遅延生成。言語切り替え時は認識結果を再利用しない。起動、負荷、勝敗・ターン認識の実測待ち|
|コレクション・開封・作成・還元|安定した連続フレームとページの重なりで判定|日本語ラベル、全角枚数、2～3文字の完全一致を追加。同名候補は維持。1文字は誤検出リスクから保留。加工別の識別、部分更新の永続化、取り消し、座標の調整は未検証・未実装を含む|
|デッキ編集・コード・必要魔素・マナカーブ・統計・バックアップ|既存の実装とテスト|日本語リソースのみ。互換性、コア、サイドボードの回帰試験待ち|
|環境デッキ|Remote.kt の MetaRepository は HSReplay の archetypes と list_decks_by_win_rate_v2、任意URLを利用。キャッシュ6時間。既存の下位帯はブロンズ～ゴールド合算|取得実行、規約、件数、パッチ、統計、5サービス比較は未確認。合算値をシルバー単独として表示しない。新フィルター、比較、作成優先度は未着手|
|更新|上流GitHub、既定オン、パッケージとバージョン確認|JP専用ID、配布先・署名保管先分離、署名比較を追加。既定オフ。設定で再有効化可能。署名と更新は未試験|

## 試験

JDK 17、Gradle 8.14.3（配布元のSHA-256と照合）、SDK 36、Build Tools 35.0.0 にて無改変版を先にビルド。無改変版の :core:test は92件、日本語版は105件、失敗・スキップともに0。日本語追加13件は合成文字列・座標によるテスト。実画像の認識率は未測定。両APKはデバッグ署名。アプリIDは com.stroexd.hsdecktracker.debug と com.stroexd.hsdecktracker.jp.debug。製品署名への切替ではバックアップを取ること。

## 環境デッキの確認

2026年12月17日16時47分55秒（日本時間、データ側のas_of）時点の HSReplay list_decks_by_win_rate_v2 の RANKED_STANDARD、BRONZE_THROUGH_GOLD、CURRENT_PATCH、ALL へのHTTP応答を取得。実際にビルドしたcore.jarで解析し、38件のデッキの本体とサイドボードがコード化・復号の往復で一致。日本語版HearthstoneJSONの8,342件を読み込み、メイン全IDが一致したものは30件。20枚または40枚の特殊構成や自動追加カードの扱いはゲーム内で要確認。デッキ名取得API、端末からの通信、利用条件、競合比較は未検証。合算成績はシルバー単独の勝率とは異なる。

環境デッキ画面の「詳細条件」から、上限魔素、最低勝率（整数％）、最低対戦数、カード名の包含・除外、不足1種類以下、不足レジェンドなし、所持率90％以上を指定できる。未照合IDがある場合は環境一覧で必要魔素を未確定と表示し、構築可能・所持条件から除外。保存後の他画面の集計は別途検証が必要。

照合資料は HearthSim/hsdata の Strings/jaJP の GAMEPLAY.txt、GLUE.txt、GLOBAL.txt。「君のターン」「取消」「全て開示」等を確認。OCRで改行が別々の行になる場合、部分一致や同名カードの誤登録に注意。ゲーム画面で正解表を作り、加工別・文字数別に正解、誤認、未検出、重複件数を比較する。

## 端末での確認順序

1. 元版だけを先に起動。普段のデータをバックアップし、自動更新と診断記録をオフにする。両版を同時に画面取得させない。
2. 両版で同じ日本語設定、画面倍率、向き、カードセットに統一。JP版の設定で言語を日本語に指定。別アプリ扱いなので所持情報は自動移行しない。バックアップの復元は空のJP版で検証する。
3. ユーザー補助は使わず画面共有から同期。作成モードを閉じ、1ページずつめくり、戻って同じページも確認。終了後に画面共有が止まるか確認。実カードを消費する操作は試験だけを目的に行わない。
4. 一覧・詳細・設定の同一画面を比較。オフライン再起動、更新失敗時の保持、対戦記録、インポート、お気に入り、検索、コードコピーを確認。診断ログには名前や画像が含まれ得るため公開しない。
5. 同一条件と時間で adb shell dumpsys meminfo、adb shell dumpsys cpuinfo、adb shell dumpsys battery を記録。認識待ち時間と熱、電池残量の差も比較する。

## 静的な権限・通信調査

AndroidManifest.xml で INTERNET、SYSTEM_ALERT_WINDOW、FOREGROUND_SERVICE、FOREGROUND_SERVICE_SPECIAL_USE、FOREGROUND_SERVICE_MEDIA_PROJECTION、POST_NOTIFICATIONS、REQUEST_INSTALL_PACKAGES、UPDATE_PACKAGES_WITHOUT_USER_ACTION を確認。別途ユーザー補助サービスあり。統合後Manifestと実通信は未調査。
api.hearthstonejson.com はカード、art.hearthstonejson.com は画像、raw.githubusercontent.com はセット名、hsreplay.net は環境デッキ、github.com は更新と報告画面。任意のデッキ一覧URLとリダイレクト先は変動。依存関係のライセンス・脆弱性監査は未完了。
更新先は getousugu/hs-deck-tracker-android。元版の暗号化鍵を保持し、改修版は signing/jp-keys.p12.enc を使う。上流の release.yml は main への反映で自動公開し得る。検証中は feature/ja のみ使用し、配布前に個人用の署名設定、鍵のバックアップ、APKとライセンスの確認を行う。
