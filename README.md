# ADOM 日本語化パッチ 第9版

Windows Steam版 ADOM（Ancient Domains of Mystery）3.3.4 用の非公式日本語化パッチです。ゲーム本体は別途必要です。

[紹介・スクリーンショット](https://zarame0141.github.io/ADOM-JP/) ｜ [第9版 ZIP をダウンロード](https://github.com/zarame0141/ADOM-JP/releases/download/r9/ADOM-Steam-3.3.4-JP.zip) ｜ [Steam](https://store.steampowered.com/app/333300/)

## 第9版の変更点

辞書に172件を追加しました。話者の口調や番号付きの依頼、射撃、背後攻撃、防具を貫く会心の一撃、装備の腐食、死因などの表示を改善しました。

## 導入方法

1. ゲームを終了し、Steam の「管理」→「ローカルファイルを閲覧」で ADOM フォルダを開きます。
2. 配布 ZIP を展開し、`Play-ADOM-JP.cmd` と `ADOM_JP` を `adom.exe` と同じ階層に置きます。
3. `Play-ADOM-JP.cmd` から起動し、グラフィック表示で遊びます。

英語で遊ぶ場合は Steam から通常起動してください。削除する場合は追加した上記2点だけを取り除いてください。

## 対応範囲

メニュー、キャラクター作成、チュートリアル、会話、クエスト、戦闘ログなどに対応。画像内の文字、ASCII 表示、辞書にないメッセージなどは英語のままです。
翻訳には PLaMo 3 Translate 2B GGUF を使用し、一部を Gemma 4 E4B と手作業で校正しました。プレイ時に翻訳モデルや通信は不要です。

同梱フォントは Noto Sans JP（SIL Open Font License 1.1）。ライセンスは ADOM_JP/FONT-LICENSE.txt に収録しています。ゲームと画面の権利は各権利者に帰属します。

SHA-256 `66994a0b18316e869ba24b9dfbeb98e1105d86acb29ee2b07adb924f3492b377`
