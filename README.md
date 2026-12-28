# ModelingSynth1 / ModelingSynth2

1970年代のウインドシンセ **Lyricon I**（Computone）を、回路図をもとにモデリングしたMac用のソフトシンセ「**ModelingSynth1**」と、**Lyricon II** をもとにモデリングした「**ModelingSynth2**」です。ウインドコントローラーやMIDIキーボードで演奏できます。

[English](#english)

アプリの名前は、version 0.2で「ModelingSynth1」と「ModelingSynth2」に変わりました。以前の名前は、使ってよいかどうか権利関係を確認しているところです。確認が終わるまでの仮の名前なので、また変わることがあります。

![ModelingSynth1 の画面](images/screenshot.png)

## ダウンロード

**[「ModelingSynth1」をダウンロード（Mac用、version 0.2.4）](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.4-mac.zip)**

**[「ModelingSynth2」をダウンロード（Mac用、version 0.2.4）](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth2/ModelingSynth2-0.2.4-mac.zip)**

**[「ModelingSynth1」のWindows版（試作、version 0.2.4）をダウンロード](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.4-windows.zip)**

押すとzipファイルのダウンロードが始まります。大きさは約300〜400KBです。Windows版は試作で、[下の説明](#windows版試作)を先に読んでください。

**うまくダウンロードできないとき**（zipが1KBもない、エラーが出るなど）は、[全部入りのzip（約5MB）](https://codeload.github.com/garage99/lyricon1_modeling/zip/refs/heads/main)を試してください。`download` フォルダの中に、アプリのzipが入っています。

前の版も残してあります。

- version 0.2.3: [ModelingSynth1](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.3-mac.zip) / [ModelingSynth2](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth2/ModelingSynth2-0.2.3-mac.zip) / [ModelingSynth1のWindows版](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.3-windows.zip)
- version 0.2.2: [ModelingSynth1](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.2-mac.zip) / [ModelingSynth2](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth2/ModelingSynth2-0.2.2-mac.zip) / [ModelingSynth1のWindows版](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.2-windows.zip)
- version 0.2.1: [ModelingSynth1](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.1-mac.zip) / [ModelingSynth2](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth2/ModelingSynth2-0.2.1-mac.zip)
- version 0.2: [ModelingSynth1](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2-mac.zip) / [ModelingSynth2](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth2/ModelingSynth2-0.2-mac.zip)

| 項目 | 内容 |
|---|---|
| 対応 | macOS 12以降 |
| 動作を確認したMac | Appleシリコン（M4 Pro）のみ |
| Intel Mac | 動くように作っていますが、**実機では検証していません** |
| Windows | ModelingSynth1だけ、試作があります（Windows 10以降の64ビット版）。確認したパソコンは1台だけです。ModelingSynth2はありません |

## Windows版（試作）

「ModelingSynth1」だけの試作です。音の計算と画面は、Mac版の0.2.4と同じものを使っています。

> **ご注意（ModelingSynth1のWindows版）**
>
> - Lenovo ThinkPad P14s（第10世代 Core i5 1.7GHz）で簡易テストをしました
> - 内蔵スピーカーとヘッドフォン出力で、大きなレイテンシはありませんでした
> - 自己判断でお使いください

**どこまで確かめたか**

- 0.2.4の起動と画面の表示は、GitHubのWindowsマシン（Windows Server 2025）で確認しました
- 上の簡易テストは、Windows 11で、0.2.3を仕上げる前の試し版を使って行いました。起動、ウインドコントローラー（MWiC）の接続、演奏を確認し、音の遅れは設定の表示で約12ミリ秒でした。音の出し方は0.2.4でも同じです
- 音の計算は、Mac版と同じプログラムを使い、Windowsでの結果がLinuxで動かした結果と一致しました

**まだ確かめていないこと**

- ほかのパソコン、Windows 10、ほかのMIDI機器
- 0.2.4で加わったプログラムチェンジでの切り替えを、実際のMIDI機器で使うこと
- メニューの「音」→「遅れを最小にする」の動作。オンの間は、ほかのアプリの音が止まります。初めて使うときは音量を下げておいてください

**起動のしかた**

1. zipを右クリックして「すべて展開」を選ぶ（zipの中から直接開くと動きません）
2. 出てきたフォルダの中の `ModelingSynth1.exe` をダブルクリックする
3. 「WindowsによってPCが保護されました」と出たら、「詳細情報」→「実行」を押す。署名のないアプリなので出る警告です

**Mac版と違うところ**

- ほかのアプリからMIDIを受けるための仮想ポート `ModelingSynth1` はありません
- MIDI機器をほかのアプリが使っていると、つながらないことがあります。そのアプリを終了してから、開き直してください
- 画面が出ないときは、Microsoftの [WebView2 ランタイム](https://developer.microsoft.com/microsoft-edge/webview2/consumer/)（無料）が必要です。Windows 11には最初から入っています
- 設定は、右上の歯車か `Ctrl+,` で開きます
- 音の遅れとCPUの負荷は、パソコンによって変わります。遅れの目安は、設定の `Audio Output` の下に出ます
- 音色と設定は `%APPDATA%\ModelingSynth1` に保存します

動いたか動かなかったかを、[Issues](../../issues)で教えてもらえると助かります。Windowsの版と、つないだMIDI機器の名前もお願いします。

## version 0.1 から新しくするとき

- 新しい「ModelingSynth1」「ModelingSynth2」を「アプリケーション」フォルダに入れてください。名前が違うので、**0.1のアプリは残ります**。終了してからゴミ箱に入れてください
- 保存した音色と設定は、そのまま引き継がれます
- ほかのアプリからMIDIで鳴らしているときは、つなぎ先を `ModelingSynth1` / `ModelingSynth2` に選び直してください

## 更新の確認と通信

アプリがインターネットに接続するのは、新しい版があるかを確かめるときだけです。

- **最初の起動:** 起動時に確認するかを聞きます。答えるまで接続しません
- **あとから変える:** 上のメニューの「アップデート」→「起動時に確認して知らせる」で、オンとオフを切り替えます
- **自分で確認する:** 「アップデート」→「最新版を確認…」を押します
- **接続先:** GitHubです。最新の版の番号と更新内容を読みます
- **伝わるもの:** IPアドレスと、アプリの名前です。音色、設定、演奏の内容は送りません

version 0.2では、起動するたびに、聞かずに確認していました。0.2.1から選べます。

## 「ModelingSynth2」の画面

![ModelingSynth2 の画面](images/screenshot-ModelingSynth2.png)

対応するMac、起動のしかた、利用の条件は、「ModelingSynth1」と同じです。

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
- **リップ:** 設定の「Lip」で、ピッチベンドかCCを選びます。CCの番号は「Lip CC」で選びます
- **音の出口:** 設定の `Audio Output` で選びます
- **音の作り方（ModelingSynth1、version 0.2.3から）:** 設定の「音源」で選びます。「回路モデリング」（初期値）は、今までと同じ音です。「実機調整」は、tone colorの波形とloudnessの歪み方を、実機の録音と記述に近づけます
- **音が止まらないとき:** `Panic` を押します
- **CPUのメーター:** `Panic` の横に、音の計算の負荷が出ます（version 0.2.2から）。80%を超えると赤くなり、100%を超えると音が途切れます

## プリセットを切り替える（version 0.2.4から）

- **矢印:** プリセット名の横の上下の矢印で、前後のプリセットに移ります。端まで行くと、反対の端に移ります
- **MIDIで切り替える:** 設定の「MIDI設定」にある「プログラムチェンジを受ける」を「オン」にします。最初は「オフ」です
  - **プログラムチェンジ:** 番号でプリセットを選びます
  - **CC96とCC97:** CC96で次へ、CC97で前へ移ります。1以上の値を受けるたびに1つ動きます
- 「MIDI ch」でチャンネルを選んでいるときは、そのチャンネルだけを受けます

番号は、プリセットの一覧の上からの順番です。一覧にない番号を受けても、何も変わりません。

| アプリ | 番号（1から数える場合） | 番号（0から数える場合） | プリセット |
|---|---|---|---|
| ModelingSynth1 | 1〜11 | 0〜10 | Manual Preset |
| | 12から | 11から | User Preset（保存した順） |
| ModelingSynth2 | 1〜8 | 0〜7 | Manual Preset |
| | 9〜19 | 8〜18 | Factory Preset |
| | 20から | 19から | User Preset（保存した順） |

番号を1から数えるか0から数えるかは、コントローラーによって違います。User Presetを消すと、その後ろの番号が1つずつ前にずれます。

## 外部のMIDIつまみで動かす（ModelingSynth1）

version 0.2.2から、Launch Control 3などのMIDIコントローラーで、画面のつまみを動かせます。コントローラー側を、**チャンネル16**の次のCC番号に設定してください。

| CC | 番号の順に |
|---|---|
| 20〜27 | glissando, timbre, reed overtones, wind threshold, filter attack, timbre attack, portamento, loudness |
| 30〜37 | w1, w.o. gain, w2, w3, w4, tone color threshold, tone color content, mixer |
| 40〜47 | f1, f2, f3, f4, f5, tuning, sens, volume |
| 50〜56 | s1, s2, s3, s4, s5, reverb, delay |
| 80〜86 | key, range, filters, mouthpiece in/out, basic overtones in/out, リバーブの種類, ディレイの種類 |

- **つまみ（20〜56）:** 初期値は、回した分だけ動くRelativeです。64が中心で、65なら右へ1、63なら左へ1動きます。0〜127の位置で動かすときは、設定の一番下の「その他」にある「外部つまみ」で「位置どおり（Absolute）」を選びます（version 0.2.2では「MIDI設定」の中にあります）
- **ボタン（80〜86）:** 64以上の値を受けるたびに、次の位置へ進みます。押したときだけ127を送る設定（Momentary）にしてください
- **使わないとき:** 同じ「外部つまみ」を「使わない」にすると、これらのCCは音源へそのまま届きます
- Launch Control 3の実機では、まだ動作を確認していません。うまく動かないときは[Issues](../../issues)で教えてください

## 説明書

**[ModelingSynth1_SoundMaking.pdf](ModelingSynth1_SoundMaking.pdf)**（「ModelingSynth1」の説明書、52ページ）

英語版: [ModelingSynth1_SoundMaking_EN.pdf](ModelingSynth1_SoundMaking_EN.pdf)（内容とページの並びは同じ）

ツマミの説明（ブロックごと）、フィルターとWOTの仕組み、矩形波・正弦波・三角波・ノコギリ波の作り方を載せています。修正の記録は[更新履歴](CHANGELOG.md)にあります。

## 使う前に知っておいてほしいこと

- **回路図からのモデリングです。** 実機をそばに置いて比べてはいません。実機と違う音や、想定していない動きをすることがあります
- **「実機調整」も、実機と同じ音ではありません。** 合わせたのは、公開されている実機の動画から測った1つの高さ（C4）のtone colorの波形です。ほかの高さや息への反応、loudnessが歪み始める位置は推定です
- **3オクターブを超える音域は、正解が分かりません。** 「ModelingSynth1」のもとになった実機のLyricon Iは3オクターブの楽器です。アプリはMIDIで来た音をそのまま鳴らすので、実機では出せない高さまで出ますが、そこでの音は保証できません
- **発振することがあります。** `SUSTAIN` を4近くまで上げると、息を止めても音が鳴り続けることがあります。高い音ほど起きやすくなります。`SUSTAIN` を下げるか、`Panic` を押してください
- **急に大きな音が出ることがあります。** 最初は `volume` を下げ、ヘッドフォンでは特に気をつけてください
- **Bluetoothのヘッドフォンは音が遅れます。** 演奏には有線をおすすめします
- **開発中の版です。** 次の版で、音や設定の中身が変わることがあります

## 利用について

- 無料で使えます。再配布の制限もありません
- 無保証です。使って起きた損害には責任を負えません
- アプリのソースコードは公開していません
- 個人が作ったもので、Computone社とは関係ありません

不具合や実機との違いに気づいたら、[Issues](../../issues)で教えてください。MacやWindowsの機種と版、つないだMIDI機器、音色の名前があると助かります。

---

## English

Software synthesizers for Mac (with a trial Windows version of ModelingSynth1): **ModelingSynth1** models the 1970s **Lyricon I** wind synthesizer (Computone) from its circuit diagram, and **ModelingSynth2** models the **Lyricon II**. Play them with a wind controller or a MIDI keyboard. The apps are shown in English unless your Mac is set to Japanese.

**[Download ModelingSynth1 (Mac, version 0.2.4)](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.4-mac.zip)**

**[Download ModelingSynth2 (Mac, version 0.2.4)](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth2/ModelingSynth2-0.2.4-mac.zip)**

**[Download ModelingSynth1 for Windows (trial, version 0.2.4)](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.4-windows.zip)**: please read [the notes below](#windows-trial) first.

Each zip file is about 300–400 KB. If a download fails or the file is less than 1 KB, try [everything in one zip (about 5 MB)](https://codeload.github.com/garage99/lyricon1_modeling/zip/refs/heads/main). The apps are in its `download` folder.

Previous versions:

- 0.2.3: [ModelingSynth1](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.3-mac.zip) / [ModelingSynth2](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth2/ModelingSynth2-0.2.3-mac.zip) / [ModelingSynth1 for Windows](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.3-windows.zip)
- 0.2.2: [ModelingSynth1](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.2-mac.zip) / [ModelingSynth2](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth2/ModelingSynth2-0.2.2-mac.zip) / [ModelingSynth1 for Windows](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.2-windows.zip)
- 0.2.1: [ModelingSynth1](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2.1-mac.zip) / [ModelingSynth2](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth2/ModelingSynth2-0.2.1-mac.zip)
- 0.2: [ModelingSynth1](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth1/ModelingSynth1-0.2-mac.zip) / [ModelingSynth2](https://garage99.github.io/lyricon1_modeling/download/ModelingSynth2/ModelingSynth2-0.2-mac.zip)

- **Requirements:** macOS 12 or later. Tested on Apple silicon (M4 Pro) only. It is built for Intel Macs too, but **has not been tested on one**. A trial Windows version of ModelingSynth1 is available (Windows 10 or later, 64-bit). There is no Windows version of ModelingSynth2.

### Windows (trial)

This is a trial build of ModelingSynth1 only. It uses the same sound engine and screen as the Mac version 0.2.4.

> **Please note (ModelingSynth1 for Windows)**
>
> - Briefly tested on a Lenovo ThinkPad P14s (10th-generation Core i5, 1.7 GHz).
> - There was no significant latency through the built-in speakers or the headphone output.
> - Please use it at your own discretion.

**What has been checked**

- Startup and the screen of 0.2.4 were checked on a GitHub Windows machine (Windows Server 2025).
- The brief test above was done on Windows 11 with a test build made just before 0.2.3: startup, connecting a wind controller (MWiC) and playing all worked. The settings showed a latency of about 12 ms. Sound output works the same way in 0.2.4.
- The sound engine is the same code as the Mac version. Its results on Windows matched the same code run on Linux.

**Not checked yet**

- Other PCs, Windows 10 and other MIDI devices.
- Switching presets with Program Change (new in 0.2.4) from a real MIDI device.
- **Sound → Minimum Latency** in the menu bar. It silences other apps while it is on. Turn the volume down before you try it for the first time.

**How to start**

1. Right-click the zip and choose **Extract All** (the app does not run from inside the zip).
2. Open the extracted folder and double-click `ModelingSynth1.exe`.
3. If "Windows protected your PC" appears, click **More info**, then **Run anyway**. It appears because the app is not signed.

**Differences from the Mac version**

- There is no virtual MIDI port for receiving MIDI from other apps.
- A MIDI device may not connect while another app is using it. Close that app and open ModelingSynth1 again.
- If the window does not appear, install Microsoft's free [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/consumer/). Windows 11 already includes it.
- Open the settings with the gear at the top right or `Ctrl+,`.
- Latency and CPU load depend on your PC. The settings show the latency under `Audio Output`.
- Presets and settings are saved in `%APPDATA%\ModelingSynth1`.

Please tell us in [Issues](../../issues) whether it worked, with your Windows version and MIDI device.

### About both apps

**About the names.** In version 0.2 the apps were renamed to ModelingSynth1 and ModelingSynth2. These are temporary names while we check whether we have the right to use the previous name, so they may change again.

**Updating from version 0.1.** The 0.1 app stays on your Mac under its old name, so quit it and move it to the Trash. Your saved presets and settings carry over. If another app sends MIDI to it, choose `ModelingSynth1` or `ModelingSynth2` as the destination again.

**Update check and network use.** The app goes online only to check for a new version.

- On first launch it asks whether to check at startup. It does not connect until you answer.
- Change this any time in the menu bar: **Updates → Check at Startup and Notify Me**. To check yourself, choose **Updates → Check for Updates…**
- It connects to GitHub to read the latest version number and what changed. GitHub receives your IP address and the app's name. Your presets, settings and playing are never sent.
- Version 0.2 checked at every startup without asking. From 0.2.1 you can choose.

**First launch.** The app is not notarized by Apple, so you need to allow it once:

1. Open the zip and move the app to your Applications folder.
2. Double-click the app. When the warning appears, click **Done** (not "Move to Trash").
3. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**, then confirm.

**Making sound.** Click the on-screen keyboard to try it. Open the gear at the top right to choose your MIDI input and audio output. Breath is read from CC2 or CC11 automatically; without either, key velocity is used. Choose pitch bend or a CC for the lip under Settings → Lip. `Panic` stops all sound. The CPU meter next to it (from 0.2.2) shows the load of the sound engine: it turns red above 80%, and sound breaks up above 100%.

**Model (ModelingSynth1, from 0.2.3).** Choose it under Settings → Sound Engine. “Circuit modeling” (default) sounds the same as before. “Matched to hardware” brings the tone color waveform and the loudness distortion closer to recordings and descriptions of the original instrument.

**Switching presets (from 0.2.4).** The up and down arrows next to the preset name move to the previous or next preset, wrapping around at the ends. To switch over MIDI, set Settings → MIDI Settings → Receive Program Change to On (it is Off by default):

- **Program Change** selects a preset by number. Numbers that are not in the list do nothing.
- **CC96** moves to the next preset and **CC97** to the previous one, each time a value of 1 or more arrives.
- If you chose a channel under MIDI ch, only that channel is received.

Numbers follow the order of the preset list. Some controllers count from 1 and others from 0:

| App | Counting from 1 | Counting from 0 | Presets |
|---|---|---|---|
| ModelingSynth1 | 1–11 | 0–10 | Manual Presets |
| | 12 and up | 11 and up | User Presets, in the order saved |
| ModelingSynth2 | 1–8 | 0–7 | Manual Presets |
| | 9–19 | 8–18 | Factory Presets |
| | 20 and up | 19 and up | User Presets, in the order saved |

Deleting a User Preset moves the ones after it up by one.

**External MIDI knobs (ModelingSynth1).** From version 0.2.2 a MIDI controller such as Launch Control 3 can turn the on-screen knobs. Set it to send these CC numbers on **channel 16**:

| CC | In order |
|---|---|
| 20–27 | glissando, timbre, reed overtones, wind threshold, filter attack, timbre attack, portamento, loudness |
| 30–37 | w1, w.o. gain, w2, w3, w4, tone color threshold, tone color content, mixer |
| 40–47 | f1, f2, f3, f4, f5, tuning, sens, volume |
| 50–56 | s1, s2, s3, s4, s5, reverb, delay |
| 80–86 | key, range, filters, mouthpiece in/out, basic overtones in/out, reverb type, delay type |

- **Knobs (20–56)** use Relative mode by default: 64 is the center, 65 turns right by 1 and 63 turns left by 1. For controllers that send positions 0–127, choose Settings → Other → External knobs → Absolute (in 0.2.2 it is under MIDI Settings).
- **Buttons (80–86)** step to the next position each time a value of 64 or more arrives. Set them to Momentary.
- Choose Off in the same setting to pass these CCs to the sound engine instead.
- This has not been tested on a real Launch Control 3 yet. Please report problems in [Issues](../../issues).

**Manual (ModelingSynth1).** [ModelingSynth1_SoundMaking_EN.pdf](ModelingSynth1_SoundMaking_EN.pdf), 52 pages: every control, how the filters and WOT work, and how to make square, sine, triangle and sawtooth waves. A [Japanese version](ModelingSynth1_SoundMaking.pdf) is also available. There is no manual for ModelingSynth2 yet.

**Please note**

- This is a model based on the circuit diagram. It has not been compared side by side with a real unit, so it may sound different or behave unexpectedly.
- “Matched to hardware” is not identical to the original either. Only the tone color waveform at one pitch (C4) was fitted, using a public video of a real unit. Other pitches, the response to breath and the point where loudness starts to distort are estimates.
- The original has a range of three octaves. The app plays higher notes, but how they should sound is unknown.
- Raising `SUSTAIN` to around 4 can make the filters self-oscillate, so a note may keep sounding after you stop blowing. Lower `SUSTAIN` or press `Panic`.
- Loud sounds can occur suddenly. Start with a low volume, especially with headphones.
- Bluetooth headphones add a noticeable delay. Use a wired connection for playing.

Free to use, and there are no restrictions on redistribution. Provided as is, with no warranty. The source code is not public. This is an independent project, not affiliated with Computone.
