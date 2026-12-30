# 更新履歴

アプリと、説明書 [ModelingSynth1_SoundMaking.pdf](ModelingSynth1_SoundMaking.pdf) の記録です。新しいものを上に書きます。

## version 0.2.5

### アプリ（ModelingSynth1・ModelingSynth2、Mac版）

- Appleのセキュリティチェックを通過した（開発者の証明書で署名し、公証を受けた）。初めて開くときも、システム設定での許可は要らない
- 音と機能は0.2.4と同じ
- Windows版は0.2.4のまま

### ModelingSynth2のMac版の差し替え（2026-12-30、ビルド17）

- 設定の「Lip」をピッチベンドにして、VCOの `Mode` を `reed` にしたとき、吹き始めの音程がずれるのを修正。ピッチベンドが中央なら、`Modulation` の位置に関係なく正しい音程で鳴る。ModelingSynth1と同じ動き
- 版の番号は0.2.5のまま。先に出した0.2.5を使っている場合は、アプリにお知らせが出ないので、もう一度ダウンロードしてください

### 公開ページ

- 「起動のしかた」を短くし、許可の操作の説明と画面の見本を外した（日本語・英語）

**English**

- ModelingSynth1 and ModelingSynth2 (Mac) have now passed Apple's security check (signed with a developer certificate and notarized), so you no longer need to allow them in System Settings the first time you open them. The sound and features are the same as in 0.2.4. The Windows versions stay at 0.2.4
- ModelingSynth2 (Mac) was replaced on 2026-12-30 (build 17, still version 0.2.5): notes no longer start out of tune when Lip is set to Pitch Bend and a VCO's `Mode` is set to `reed`. With pitch bend centered, notes play in tune at any `Modulation` setting, as in ModelingSynth1. If you have the earlier 0.2.5, the app will not notify you, so please download it again
- Shortened the first-launch instructions in the README and removed the pictures

## version 0.2.4

### アプリ（ModelingSynth1・ModelingSynth2、Mac版）

- 音色を追加
- プリセット名の横に、前後のプリセットへ移る上下の矢印を追加
- 設定の「MIDI設定」に「プログラムチェンジを受ける」を追加。最初はオフ。オンにすると、プログラムチェンジの番号でプリセットを選べる。CC96で次へ、CC97で前へ移る
- 更新の確認で、版の3つ目の数字を小数のように比べるようにした（0.2.35のような番号のあとの版も、新しい版と判定するため）

### ModelingSynth2のMac版の差し替え（2026-12-28、ビルド14）

- 音をつなげて吹いても、音が替わるたびに鳴り直すように聞こえるのを修正。音が替わるたびに約3.4ミリ秒息を切る処理（音の切れ目）をなくした。トリルでの音量の変動は、約5〜6dBから1dB未満になった（計算）
- 版の番号は0.2.4のまま。先に出した0.2.4を使っている場合は、アプリにお知らせが出ないので、もう一度ダウンロードしてください

### Windows版（ModelingSynth1、試作）

- Mac版の0.2.4と同じ中身（音色、プリセットの矢印、プログラムチェンジ、更新の確認）
- 公開ページに、簡易テストをしたパソコンと結果の注意書きを追加

### Windows版（ModelingSynth2、試作）

- ModelingSynth2のWindows版を、試作として初めて公開。中身はMac版の0.2.4（ビルド14）と同じで、音の切れ目の直しも入っている
- 公開前の試し版を、ノートパソコン（ThinkPad P14s）1台で簡易テストし、音の切れ目のほかに問題はなかった。直したあとの版は、起動と画面をGitHubのWindowsマシンで確認

### 公開ページ

- ダウンロードの表記を「ModelingSynth1_mac-v0.2.4」の形にした。zipのファイル名は変わらない
- 前の版の一覧をなくした。2026-12-29に、0.2.4より前の版の公開を終えた
- Windows版の「試作」の表記を外した
- 公開ページと、説明書（日本語・英語）2ページの画面の画像を差し替え
- 「起動のしかた」に、Macで最初に開くときの3つの画面の見本を追加（日本語・英語）
- 「プリセットを切り替える」と「外部のMIDIつまみで動かす」の説明を外した。アプリの機能は変わらない（日本語・英語）
- Windows版の説明を短くし、注意書きを追記（日本語・英語）
- 「version 0.1 から新しくするとき」を外し、「更新の確認と通信」の見出しを「アップデートについて」に変更（日本語・英語）

**English**

- ModelingSynth1 and ModelingSynth2 (Mac), and ModelingSynth1 for Windows (trial): a new preset, arrows next to the preset name for stepping through presets, and “Receive Program Change” in MIDI Settings (off by default; CC96 = next, CC97 = previous)
- ModelingSynth2 (Mac) was replaced on 2026-12-28 (build 14, still version 0.2.4): slurred notes no longer sound retriggered at every note change. If you have the earlier 0.2.4, the app will not notify you, so please download it again
- The update check now compares the third number of the version like a decimal (0.2.3 < 0.2.35 < 0.2.4)
- Added a note about the brief Windows test to the README
- Replaced the screenshots in the README and on page 2 of the manual
- Added a picture of the three first-launch screens on a Mac to the README (Japanese and English)
- Removed the “Switching presets” and “External MIDI knobs” sections from the README (the features in the apps are unchanged), and shortened and updated the notes on the Windows versions
- Removed “Updating from version 0.1” from the README and renamed “Update check and network use” to “About updates”
- First trial version of ModelingSynth2 for Windows, with the same contents as the Mac version 0.2.4 (build 14)
- Download links are now labeled like “ModelingSynth1_mac-v0.2.4” (the zip file names are unchanged), previous versions are no longer listed (versions before 0.2.4 were withdrawn on 2026-12-29), and the Windows versions are no longer labeled “trial”

## version 0.2.3

### アプリ（ModelingSynth1、Mac版）

- 設定に「音の作り方」を追加。「回路モデリング」（初期値）は0.2.2と同じ音。「実機調整」は、tone colorの波形とloudnessの歪み方を、実機の録音と記述に近づける
  - tone colorは、公開されている実機の動画から測ったC4の倍音に合わせた。奇数倍音の差は、6.7dBから0.8dBに縮まった（計算）
  - loudnessは、強く吹いたとき5あたりから歪む（推定。実機の記述には食い違いがある）
- 設定の名前を、Breath、Lip、Lip CC、ベンド、MIDI chに変えた。Lip CCの最初の番号を1から3に変えた（リップにCCを使っている人の番号は変わらない）
- 「外部つまみ」を、一番下の「その他」に移した
- 「オクターブ」をなくした。前に変えていた場合も0に戻るので、コントローラー側で変えてください
- 設定の一番上に、アプリ名、版、ビルド日を表示。各まとまりを開け閉めできるようにした

### アプリ（ModelingSynth2、Mac版）

- 設定の名前を、Breath、Lip、Lip CC、ベンド、MIDI chに変えた。「VCOの揺れ」を、一番下の「その他」に移した
- 「オクターブ」をなくした。前に変えていた場合も0に戻るので、コントローラー側で変えてください
- 「音の切れ目」をなくし、「あり（実機どおり）」に固定した
- 設定の一番上に、アプリ名、版、ビルド日を表示。各まとまりを開け閉めできるようにした

### Windows版（ModelingSynth1、試作）

- Mac版の0.2.3と同じ中身（「音の作り方」、設定の整理、ビルド日の表示）
- 音の遅れを短くした（確認したパソコンでは、設定の表示が約20ミリ秒から約12ミリ秒に）
- 音の計算の負荷を減らした（確認したパソコンでは、最大110%ほどから30%ほどに）。「回路モデリング」の音は0.2.2と同じ
- CPUのメーターが、実際より大きく出ることがあったのを修正
- メニューの「音」に「遅れを最小にする」を追加（実際のパソコンでは未確認。最初はオフ）
- 仕上げる前の試し版を、Windows 11のノートパソコン1台で使い、起動、ウインドコントローラーの接続、演奏を確認

### 説明書（日本語版・英語版）

- 26ページ: リップの信号の選び方を、新しい設定の名前に合わせた
- 35・49ページ: tone colorとloudnessの説明に、2つのモードの違いを追加
- 52ページ: 「音の作り方：回路モデリングと実機調整」を追加

**English**

- ModelingSynth1 (Mac): new “Model” menu in Settings. “Circuit modeling” (default) sounds the same as 0.2.2. “Matched to hardware” brings the tone color waveform and the loudness distortion closer to recordings and descriptions of the original instrument. The tone color was fitted at C4 only, and the point where loudness starts to distort is an estimate
- Settings were tidied up: “External knobs” moved to “Other” at the bottom, “Octave” was removed (it returns to 0; change the octave on your controller), the default “Lip CC” is now 3, the app name, version and build date are shown at the top, and each section can be folded
- ModelingSynth2 (Mac): the same tidied-up settings. “VCO drift” moved to “Other”, “Octave” was removed, and “Key blanking” is now always on, as on the original instrument
- ModelingSynth1 for Windows (trial): the same changes as the Mac version, plus shorter latency (from about 20 ms to about 12 ms on the PC we checked), a lower CPU load (from a peak of about 110% to about 30% on that PC), a fix for the CPU meter sometimes reading too high, and a new “Minimum Latency” in the Sound menu (off by default, not yet tested on a real PC). A test build made just before 0.2.3 was checked on one Windows 11 laptop with a wind controller
- Manual (Japanese and English): updated pages 26, 35 and 49, and added page 52 about the two models

## 2026-12-28

### Windows版（ModelingSynth1、試作）

- ModelingSynth1のWindows版を、試作として公開。音の計算と画面はMac版の0.2.2と同じ。起動と画面はGitHubのWindowsマシンで、音の出口は互換ソフト（Wine）でだけ確認。ふつうのWindowsパソコンでの音とMIDIは未確認。くわしくは[公開ページ](README.md#windows版)

**English**

- First trial version of ModelingSynth1 for Windows, with the same sound engine and screen as the Mac version 0.2.2. Startup and the screen were checked on a GitHub Windows machine and sound output only in Wine. Sound and MIDI have not been tested on an ordinary Windows PC. See the [README](README.md#windows)

### 公開ページ

- ダウンロードのリンクを押すと「Error loading page」と出ることがあったため、zipを直接開くリンクに変えました（Download links now go straight to the zip files, because they sometimes showed "Error loading page"）
- ダウンロード元をGitHub Pagesに切り替えました（Downloads are now served from GitHub Pages）
- うまくダウンロードできないときのために、別の配信元から取れる「全部入りのzip」のリンクを追加しました（Added a backup link: everything in one zip, served from a different host）

### 説明書

- 英語版 [ModelingSynth1_SoundMaking_EN.pdf](ModelingSynth1_SoundMaking_EN.pdf) を追加（51ページ。内容とページの並びは日本語版と同じ。日本語版は変わっていません）

**English**

- The ModelingSynth1 manual is now available in English: [ModelingSynth1_SoundMaking_EN.pdf](ModelingSynth1_SoundMaking_EN.pdf) (51 pages, same contents as the Japanese version)

## version 0.2.2

### アプリ（ModelingSynth1）

- 外部のMIDIつまみ（Launch Control 3など）で、画面のつまみを動かせるようにした。CCの番号は[公開ページ](README.md)に記載。設定に「外部つまみ」を追加（Launch Control 3の実機では未確認）

### アプリ（ModelingSynth1とModelingSynth2）

- `Panic` の横に、CPUの負荷のメーターを付けた。80%を超えると赤くなる

**English**

- ModelingSynth1: turn the on-screen knobs from an external MIDI controller such as Launch Control 3 (not yet tested on a real unit). The CC numbers are in the [README](README.md#english)
- Both apps: new CPU load meter next to `Panic`. It turns red above 80%

### ダウンロード

- 前の版（version 0.2.1と0.2）も、公開ページに残しました（Versions 0.2.1 and 0.2 are still available）

## version 0.2.1

### アプリ（ModelingSynth1とModelingSynth2）

- 上のメニューに「アップデート」を追加。「最新版を確認…」と「起動時に確認して知らせる」（オン・オフ）
- 最初の起動で、更新の確認のためにGitHubに接続することを伝え、起動時に確認するかを聞くようにした。答えるまで接続しない
- 更新の確認で送る内容を、アプリの名前だけに減らした（IPアドレスは通信の仕組み上、GitHubに伝わる）

**English**

- New "Updates" menu: "Check for Updates…" and "Check at Startup and Notify Me" (on/off)
- On first launch the app says that checking connects to GitHub and asks whether to check at startup. It does not connect until you answer
- The update check now sends only the app's name (GitHub also sees your IP address, as with any connection)

### ダウンロード

- 前の版（version 0.2）も、公開ページからダウンロードできるように残しました（Version 0.2 is still available on the download page）

### 説明書（51ページになりました）

- 51ページ「更新の確認と通信」を追加（ほかのページは変わっていません）

## 2026-12-27

### アプリ（version 0.2）

- 「ModelingSynth1」
  - アプリの名前を「ModelingSynth1」に変えました
  - アイコンを新しくしました
  - 起動時に新しい版を確認する機能をつけました
- 「ModelingSynth2」
  - アプリの名前を「ModelingSynth2」に変えました
  - 音色「Elliot」と「Scott」を追加しました
  - 起動時に新しい版を確認する機能をつけました
- 名前を変えた理由: 以前の名前を使ってよいか、権利関係を確認しているため。「ModelingSynth1」「ModelingSynth2」は確認が終わるまでの仮の名前です

**English (version 0.2)**

- ModelingSynth1: new name, new app icon, checks for a new version at startup
- ModelingSynth2: new name, new presets Elliot and Scott, checks for a new version at startup
- Why the names changed: we are checking whether we have the right to use the previous name. ModelingSynth1 and ModelingSynth2 are temporary names until then

### 説明書

- 表紙、画面の図、本文、参考資料の表記を、新しい名前「ModelingSynth1」に合わせて変更（説明の内容とページの並びは同じ）
- ファイル名を `ModelingSynth1_SoundMaking.pdf` に変更

## 2026-12-26

### アプリ

- 「ModelingSynth1」version 0.1 を公開（Mac用）
- 「ModelingSynth2」version 0.1 を公開（Mac用）

### 説明書（50ページになりました）

- 2〜8ページ: ツマミの説明を、ブロックごとに追加
- 43〜48ページ: 矩形波、正弦波、三角波、ノコギリ波の作り方を追加
- これに伴い、以前の2〜35ページは7ページずつ後ろへ、36〜37ページ（確かさと参考資料）は49〜50ページへ移動
- TIMBREのページ（今の29ページ）: BOTとWOTへの影響を追加
  - 0では偶数倍音がほぼなく、F2とF4でも2倍音と4倍音は出せない
  - 8近くではF1の音が弱くなり、WOTも小さく、丸い音になる

## 2026-12-25

- スイッチの説明を2ページ追加（37ページになりました）
  - 17ページ: basic overtones（BOT）の in / out スイッチ
  - 19ページ: mouthpiece control の in / out スイッチ
  - これに伴い、以前の17ページは18ページに、以前の18ページ以降は2ページずつ後ろへずれました
- 初版を公開（35ページ）
