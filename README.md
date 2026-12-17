# HS Deck Tracker JP

ハースストーンの日本語版を対象にしたAndroid用デッキトラッカーです。手持ちのカードを登録して、環境デッキごとの不足カードと必要魔素を調べられます。対戦中は同じ端末上で残りのカードや相手のプレイを確認できます。

**[日本語版APKをダウンロード（1.5.0 試験版2・約68 MiB）](https://github.com/getousugu/hs-deck-tracker-android/releases/download/jp-1.5.0-test2/HS-JP-1.5.0-test2.apk)**  
[リリースノート](https://github.com/getousugu/hs-deck-tracker-android/releases/tag/jp-1.5.0-test2) · [対応ソース一式](https://github.com/getousugu/hs-deck-tracker-android/releases/download/jp-1.5.0-test2/HS-JP-source-test2.zip) · [上流の英語版README](https://github.com/stroexd/hs-deck-tracker-android/blob/05a5fe31877c7b738826bdb508519f0f7aa178e9/README.md)

> **試験版です。** Android 8.0以降のARM64・ARMv7向けにビルドしています。実機での動作、日本語OCRの精度、加工別の枚数判定は未検証です。最初は少数のページで結果を確認してください。

## インストールと初期設定

1. Android端末で上のAPKを開きます。インストール元の許可を求められた場合は、ダウンロードに使ったアプリだけを許可してください。インストール後に許可を戻せます。
2. **HS Deck Tracker JP** を起動し、設定の「アプリとカードの言語」で「日本語」を選択します。初回は通信できる状態でカードデータの読み込みを待ちます。
3. コレクションで「ハースストーンから同期」を選びます。画面共有を許可し、ハースストーンのコレクションを横画面で開きます。
4. 作成モードを閉じてページをゆっくりめくります。反応しない場合はオーバーレイの「このページを再読取」を押し、最大6秒間ページを動かさずに待ちます。集計を確認して「保存」を押したら画面共有を停止し、所持枚数を確認します。ゲーム内のページ操作は自分で行います。

ユーザー補助を使う場合の表示名は「HS Deck Tracker JP（画面読み取り）」です。カード詳細でのクラッシュは原因調査中です。再発した場合は設定の「直近のクラッシュ」で例外の種類と発生箇所を確認・削除できます。端末外への自動送信はありません。

元版と日本語試験版は別アプリとして併用できます。データは自動移行されません。再インストールや署名の異なる版への切り替え前には、設定から「バックアップを作成」を実行してください。

## 手持ちで組めるデッキを探す

「環境」でスタンダードまたはワイルドを選びます。魔素を使わずに組む場合は「今すぐ構築可能」を選択します。「詳細条件」では以下を組み合わせられます。

- 上限魔素、最低勝率、最低対戦数
- 不足1種類以下、不足レジェンドなし、所持率90％以上
- デッキに含めるカード名、除外するカード名

「ブロンズ～ゴールド」は3ランク帯の合算です。シルバー単独の勝率は示していません。未照合カードがある場合、環境一覧では必要魔素を未確定とします。実際にカードを作成する前に、ゲーム内の不足枚数と照合してください。

## 機能と検証状況

| 項目 | 試験版2の状況 |
| --- | --- |
| 日本語対応 | 画面文言、ML Kit日本語モデル、濁点・半濁点、全角枚数、短いカード名への対応を追加 |
| コレクション | スキャン、パック開封、作成・還元の既存処理に日本語の認識語を追加 |
| デッキと対戦 | デッキ編集・コード変換、マナカーブ、カード図鑑、オーバーレイ、対戦履歴・統計を継承 |
| JVMテスト | 上流92件、日本語版107件が合格。再読取時の重複防止、カード別の集計も検証 |
| 環境データ | 2026年12月17日のHSReplay応答38件でデッキコードの往復変換を確認。うち30件で本体の全カードIDが日本語DBに一致 |
| APK | デバッグ署名とネイティブライブラリの16 KBアライメントを確認。端末試験は未実施 |

## 画面共有とプライバシー

文字認識は端末内で行います。オーバーレイには「他のアプリの上に重ねて表示」が必要です。手動の画面共有を使う場合、ユーザー補助サービスを有効にする必要はありません。診断記録には画面画像やプレイヤー名が含まれ得るため、公開の場に添付する前に内容を確認してください。

カードデータ・画像の取得にはHearthstoneJSON、環境情報の取得にはHSReplay.netなどへの通信が発生します。外部サービスの仕様やアクセス制限によって取得できない場合があります。

## ビルドと配布

試験版2のビルドには **[HS-JP-source-test2.zip](https://github.com/getousugu/hs-deck-tracker-android/releases/download/jp-1.5.0-test2/HS-JP-source-test2.zip)** を使用してください。リリースタグ作成時のブランチには未反映の変更があり、GitHubが自動生成するソースアーカイブとは内容が異なります。

LinuxでJDK 17、Android SDK Platform 36、Build Tools 35.0.0を用意し、ANDROID_HOMEを設定して展開先で実行します。

```sh
bash gradlew :core:test :app:assembleDebug -PversionCode=10501 -PversionName=1.5.0-test2
```

出力先は `app/build/outputs/apk/debug/app-debug.apk` です。試験版のアプリIDは `com.stroexd.hsdecktracker.jp.debug` です。

**配布APKのSHA-256**

```text
97ef88bbea5bbb55977917b29586ad28698e32e12c57fbd0e07e391002f77820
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
