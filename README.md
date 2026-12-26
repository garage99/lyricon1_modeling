# Lyricon I Modeling Synthesizer

1970年代のウインドシンセ **Lyricon I**（Computone）を、回路図をもとに再現したMac用のソフトシンセです。ウインドコントローラーやMIDIキーボードで演奏できます。

[English](#english)

![アプリの画面](images/screenshot.png)

## ダウンロード

**[最新版をダウンロード（Mac用、version 0.1）](download/Lyricon1/Lyricon1-Modeling-Synthesizer-0.1-mac.zip?raw=true)**

押すと `Lyricon1-Modeling-Synthesizer-0.1-mac.zip` のダウンロードが始まります。

| 項目 | 内容 |
|---|---|
| 対応 | macOS 12以降 |
| 動作を確認したMac | Appleシリコン（M4 Pro）のみ |
| Intel Mac | 動くように作っていますが、**実機では検証していません** |
| Windows | 対応していません。公開の予定もありません |

## Lyricon II もできました

![Lyricon II の画面](images/screenshot-lyricon2.png)

**[Lyricon II Modeling Synthesizer をダウンロード（Mac用、version 0.1）](download/Lyricon2/Lyricon2-Modeling-Synthesizer-0.1-mac.zip?raw=true)**

対応するMac、起動のしかた、利用の条件は、下のLyricon I版と同じです。

## 起動のしかた

このアプリはAppleの公証を受けていないため、**最初の1回だけ**次の操作が必要です。

1. ダウンロードしたzipをダブルクリックして開く
2. 出てきたアプリを「アプリケーション」フォルダに入れる
3. アプリをダブルクリックする。警告が出たら「完了」を押す（**「ゴミ箱に入れる」は押さない**）
4. 「システム設定」→「プライバシーとセキュリティ」を開き、下のほうにある「このまま開く」を押す
5. もう一度確認が出たら「このまま開く」（または「開く」）を押す。パスワードを求められることがあります

次からは、ダブルクリックだけで起動します。くわしくは[Appleの説明](https://support.apple.com/ja-jp/102445)をご覧ください。

## 音の出し方

- **まず試す:** 画面右下の鍵盤を押すと音が出ます。`Test Breath` は息の強さです
- **MIDI機器をつなぐ:** 右上の歯車で設定を開き、`MIDI Input` で使う機器にチェックを付けます
- **息:** CC2（ブレス）かCC11を自動で受けます。どちらもなければ、鍵盤の強さで鳴ります
- **リップ:** 設定の「リップの入力」で、ピッチベンドかCCを選びます
- **音の出口:** 設定の `Audio Output` で選びます
- **音が止まらないとき:** `Panic` を押します

## 説明書

**[Lyricon1_SoundMaking.pdf](Lyricon1_SoundMaking.pdf)**（50ページ）

ツマミの説明（ブロックごと）、フィルターとWOTの仕組み、矩形波・正弦波・三角波・ノコギリ波の作り方を載せています。修正の記録は[更新履歴](CHANGELOG.md)にあります。

## 使う前に知っておいてほしいこと

- **回路図からのモデリングです。** 実機とは比べていません。実機と違う音や、想定していない動きをすることがあります
- **3オクターブを超える音域は、正解が分かりません。** 実機のLyricon Iは3オクターブの楽器です。アプリはMIDIで来た音をそのまま鳴らすので、実機では出せない高さまで出ますが、そこでの音は保証できません
- **発振することがあります。** `SUSTAIN` を4近くまで上げると、息を止めても音が鳴り続けることがあります。高い音ほど起きやすくなります。`SUSTAIN` を下げるか、`Panic` を押してください
- **急に大きな音が出ることがあります。** 最初は `volume` を下げ、ヘッドフォンでは特に気をつけてください
- **Bluetoothのヘッドフォンは音が遅れます。** 演奏には有線をおすすめします
- **開発中の版です。** 次の版で、音や設定の中身が変わることがあります

## 利用について

- 無料で使えます。再配布の制限もありません
- 無保証です。使って起きた損害には責任を負えません
- アプリのソースコードは公開していません
- 個人が作ったもので、Computone社とは関係ありません

不具合や実機との違いに気づいたら、[Issues](../../issues)で教えてください。Macの機種、macOSの版、つないだMIDI機器、音色の名前があると助かります。

---

## English

A software synthesizer for Mac that models the 1970s **Lyricon I** wind synthesizer (Computone) from its circuit diagram. Play it with a wind controller or a MIDI keyboard. The app is shown in English unless your Mac is set to Japanese.

**[Download the latest version (Mac, version 0.1)](download/Lyricon1/Lyricon1-Modeling-Synthesizer-0.1-mac.zip?raw=true)**

- **Requirements:** macOS 12 or later. Tested on Apple silicon (M4 Pro) only. It is built for Intel Macs too, but **has not been tested on one**. There is no Windows version, and none is planned.

**Lyricon II is ready too: [download Lyricon II Modeling Synthesizer (Mac, version 0.1)](download/Lyricon2/Lyricon2-Modeling-Synthesizer-0.1-mac.zip?raw=true).** Requirements, first launch and terms are the same.

**First launch.** The app is not notarized by Apple, so you need to allow it once:

1. Open the zip and move the app to your Applications folder.
2. Double-click the app. When the warning appears, click **Done** (not "Move to Trash").
3. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**, then confirm.

**Making sound.** Click the on-screen keyboard to try it. Open the gear at the top right to choose your MIDI input and audio output. Breath is read from CC2 or CC11 automatically; without either, key velocity is used. `Panic` stops all sound.

**Please note**

- This is a model based on the circuit diagram. It has not been compared with a real unit, so it may sound different or behave unexpectedly.
- The original has a range of three octaves. The app plays higher notes, but how they should sound is unknown.
- Raising `SUSTAIN` to around 4 can make the filters self-oscillate, so a note may keep sounding after you stop blowing. Lower `SUSTAIN` or press `Panic`.
- Loud sounds can occur suddenly. Start with a low volume, especially with headphones.
- Bluetooth headphones add a noticeable delay. Use a wired connection for playing.

Free to use, and there are no restrictions on redistribution. Provided as is, with no warranty. The source code is not public. This is an independent project, not affiliated with Computone. The [manual](Lyricon1_SoundMaking.pdf) is in Japanese.
