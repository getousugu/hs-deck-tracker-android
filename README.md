# HS Deck Tracker JP

[権限を削減した検証版 1.5.0-audit と対応ソース](https://github.com/getousugu/hs-deck-tracker-android/releases/tag/jp-1.5.0-audit)

> [!WARNING]
> 旧試験版4のダウンロード時に「有害」と表示されたという報告があります。警告の発生元と原因は未確定です。試験版4は配布停止中です。検証版も実機およびGoogleの判定は未確認です。警告が出た場合はインストールを中止し、保護機能を無効にしないでください。

検証版ではユーザー補助による自動取得とアプリ内更新を停止しました。画面取得にはAndroidの画面共有を使用します。重ねて表示する権限と通信機能は残ります。旧試験版とは別アプリで、データは自動移行されません。リリースに添付した HS-JP-security-review-source.zip が対応ソースです。GitHub自動生成のソースには未反映の変更があります。

以下は試験版4の仕様記録です。
## 加工別に登録する

- 同じ加工だけのスキャンでは保存前に加工を指定します。カードごとの変更も可能です。
- 混在では[ゴールデン検索](https://hearthstone.blizzard.com/ja-jp/news/20056284)とカードを連続検出すると新規増加分だけをゴールデンに分類します。検出表示を確認してください。
- 既に通常として登録した分はカード詳細で「通常1枚をシグネチャーに振り替え」などを使います。合計枚数と魔素は変わりません。
- カード枠やパック開封時の加工自動判定は未対応です。シグネチャーとダイヤモンドは手動指定です。

## 手持ちで組めるデッキを探す

環境デッキ一覧のコピーアイコンからコードを取得できます。カードの詳細で画像を押すと拡大表示します。

「環境」でスタンダードまたはワイルドを選びます。魔素を使わずに組む場合は「今すぐ構築可能」を選択します。「詳細条件」では以下を組み合わせられます。

- 上限魔素、最低勝率、最低対戦数
- 不足1種類以下、不足レジェンドなし、所持率90％以上
- デッキに含めるカード名、除外するカード名

「ブロンズ～ゴールド」は3ランク帯の合算です。シルバー単独の勝率は示していません。未照合カードがある場合、環境一覧では必要魔素を未確定とします。実際にカードを作成する前に、ゲーム内の不足枚数と照合してください。

## 機能と検証状況

| 項目 | 試験版4の状況 |
| --- | --- |
| 日本語対応 | 画面文言、ML Kit日本語モデル、濁点・半濁点、全角枚数、短いカード名への対応を追加 |
| コレクション | スキャン、パック開封、作成・還元の既存処理に日本語の認識語を追加 |
| デッキと対戦 | デッキ編集・コード変換、マナカーブ、カード図鑑、オーバーレイ、対戦履歴・統計を継承 |
| JVMテスト | 上流92件、日本語版134件が合格。再読取時の重複防止、カード別の集計も検証 |
| 環境データ | 2026年12月17日のHSReplay応答38件でデッキコードの往復変換を確認。うち30件で本体の全カードIDが日本語DBに一致 |
| APK | デバッグ署名とネイティブライブラリの16 KBアライメントを確認。端末試験は未実施 |

## 原作・ライセンス

[stroexd / HS Deck Tracker for Android](https://github.com/stroexd/hs-deck-tracker-android) の v1.5.0（05a5fe3）を基にした日本語改良版です。原作の著作権表示を保持し、[GNU GPL v3](LICENSE) に従って配布します。

## Credits & disclaimer

Card data and images: [HearthstoneJSON](https://hearthstonejson.com) by HearthSim; set names and menu texts:
[HearthSim/hsdata](https://github.com/HearthSim/hsdata).
Meta statistics: [HSReplay.net](https://hsreplay.net) (unofficial use of the public website API).
Russian text recognition: [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)'s PP-OCRv5 models (Apache-2.0),
converted by `scripts/ocr-models.sh` and run with [ONNX Runtime](https://onnxruntime.ai) (MIT).

This is an unofficial fan project and is not affiliated with or endorsed by Blizzard Entertainment, HSReplay.net,
HearthSim or HearthPwn. Hearthstone® is a registered trademark of Blizzard Entertainment, Inc.
