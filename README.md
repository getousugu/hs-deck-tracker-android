# HS Deck Tracker JP

ハースストーンの日本語版を対象にしたAndroid用デッキトラッカーです。手持ちのカードを登録して、環境デッキごとの不足カードと必要魔素を調べられます。対戦中は同じ端末上で残りのカードや相手のプレイを確認できます。

**[日本語版APKをダウンロード（1.5.0 試験版4・約68 MiB）](https://github.com/getousugu/hs-deck-tracker-android/releases/download/jp-1.5.0-test4/HS-JP-1.5.0-test4.apk)**  
[リリースノート](https://github.com/getousugu/hs-deck-tracker-android/releases/tag/jp-1.5.0-test4) · [対応ソース一式](https://github.com/getousugu/hs-deck-tracker-android/releases/download/jp-1.5.0-test4/HS-JP-source-test4.zip) · [上流の英語版README](https://github.com/stroexd/hs-deck-tracker-android/blob/05a5fe31877c7b738826bdb508519f0f7aa178e9/README.md)

> **試験版です。** Android 8.0以降のARM64・ARMv7向けにビルドしています。実機での動作、日本語OCRの精度、加工別の枚数判定は未検証です。最初は少数のページで結果を確認してください。

## インストールと初期設定

1. Android端末で上のAPKを開きます。インストール元の許可を求められた場合は、ダウンロードに使ったアプリだけを許可してください。インストール後に許可を戻せます。
2. **HS Deck Tracker JP** を起動し、設定の「アプリとカードの言語」で「日本語」を選択します。初回は通信できる状態でカードデータの読み込みを待ちます。
3. コレクションで「ハースストーンから同期」を選びます。画面共有を許可し、ハースストーンのコレクションを横画面で開きます。
4. 作成モードを閉じ、ページを静止させて読み取ります。待機中のオーバーレイからも「カードを読取」で開始できます。ゲーム内の操作はすべて手動です。
5. パネルの「−」で小さくします。上の丸は集計した種類数、下の丸が再読取ボタンです。画面を静止させて押すと、最大6秒間再確認します。✓ は集計更新、＝ は追加なし、！ は未確認です。すべてのカードが読めたことを保証する表示ではありません。カードに重なる場合は上の丸をドラッグして移動してください。
6. 上の丸からパネルを開いて「保存」を押します。先に訂正したい場合は保存せずにアプリの「コレクション」に戻り「読み取り結果を確認・訂正」を開きます。0にした項目は同期から除外します。手動の画面共有は終了後に停止してください。
7. 直前の同期は同じアプリプロセス内で、他の所持データ変更がない間だけ「コレクション」から取り消せます。読み取り結果が登録済みの枚数より少なくても自動で減らしません。

日本語の同期では全画面と、横4列×2段を想定した拡大領域を照合します。位置の異なる端末では一部を見落とす可能性があります。パックで1〜4枚しか判別できない場合は確認して保存します。画像の切り出しは端末内で行います。

ユーザー補助を使う場合の表示名は「HS Deck Tracker JP（画面読み取り）」です。カード詳細で使う正規表現の構文エラーを修正しました。実機での解消は未確認です。再発した場合は設定の「直近のクラッシュ」で例外の種類と発生箇所を確認・削除できます。端末外への自動送信はありません。

元版と日本語試験版は別アプリとして併用できます。データは自動移行されません。再インストールや署名の異なる版への切り替え前には、設定から「バックアップを作成」を実行してください。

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

## 画面共有とプライバシー

文字認識は端末内で行います。オーバーレイには「他のアプリの上に重ねて表示」が必要です。手動の画面共有を使う場合、ユーザー補助サービスを有効にする必要はありません。診断記録には画面画像やプレイヤー名が含まれ得るため、公開の場に添付する前に内容を確認してください。

カードデータ・画像の取得にはHearthstoneJSON、環境情報の取得にはHSReplay.netなどへの通信が発生します。外部サービスの仕様やアクセス制限によって取得できない場合があります。

## ビルドと配布

試験版4のビルドには **[HS-JP-source-test4.zip](https://github.com/getousugu/hs-deck-tracker-android/releases/download/jp-1.5.0-test4/HS-JP-source-test4.zip)** を使用してください。ZIPにはコミット e21ff2d までの履歴を含む HS-JP.bundle を同梱しています。展開後に `git clone -b feature/ja HS-JP.bundle tracker-jp` で履歴付きの作業ツリーを復元できます。リリースタグ作成時のブランチには未反映の変更があり、GitHubが自動生成するソースアーカイブとは内容が異なります。

LinuxでJDK 17、Android SDK Platform 36、Build Tools 35.0.0を用意し、ANDROID_HOMEを設定して展開先で実行します。

```sh
bash gradlew :core:test :app:assembleDebug -PversionCode=10503 -PversionName=1.5.0-test4
```

出力先は `app/build/outputs/apk/debug/app-debug.apk` です。試験版のアプリIDは `com.stroexd.hsdecktracker.jp.debug` です。

**配布APKのSHA-256**

```text
4709abe3db2b7ba485176f888005f68472cd1a8c7ebdf7672b9661c670f38bdc
```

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
