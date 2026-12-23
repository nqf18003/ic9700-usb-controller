# IC-9700 USB コントローラー (for CW)

**▶ 使う（公開ページ）: https://nqf18003.github.io/ic9700-usb-controller/**

**⬇ ダウンロード（パソコン用 zip。インターネットが無くても使える）: https://github.com/nqf18003/ic9700-usb-controller/releases/latest**

[English is below](#ic-9700-usb-controller-for-cw-1)

パソコンの Chrome・Edge から、USB ケーブルで Icom IC-9700 につなぎ、周波数・RIT・CW（モールス文の送信も）・送信パワー・
モード・フィルター・受信（P.AMP・NOTCH・NB・NR）・バンド（144／430／1200 MHz）を操作するウェブページです。
[IC-705 Bluetooth コントローラー](https://nqf18003.github.io/ic705-bt-controller/)を元に作りました。

> 試作です。2026-11-23 の版は、作者の IC-9700 でおおむね動きました。そのあとの直しは「デモ」でだけ確かめていて、実機ではまだ試していません。
> 個人が作ったもので、Icom とは関係ありません。使うときは自己責任でお願いします。モールス文の「送信」や定型文のボタンを押すと、本当に電波が出ます。

## 使えるもの
- パソコン（Windows など）の **Chrome** か **Edge**（Web Serial という機能を使います）。
- Firefox・Safari・スマホでは使えません。「デモ」ボタンで画面だけは試せます。

## はじめてつなぐとき
1. IC-9700 の背面の [USB] 端子とパソコンを USB ケーブルでつなぎます。Icom の USB ドライバーを入れておきます（Icom のホームページからダウンロード）。
2. 本体の MENU → SET → 外部端子 → CI-V で、次のようにします（どれも初期設定のまま）。
   - CI-V アドレス: **A2**
   - CI-V USB ポート: **［REMOTE］から切断**
   - CI-V USB ボーレート: **オート**（数字を決めているときは、ページの「つなぐ」の上で同じ数字を選ぶ）
   - CI-V USB エコーバック: **OFF**
3. ページの「つなぐ」を押すと COM ポートの一覧が出ます。IC-9700 の分が 2 つ出るので、**番号の小さいほう**を選びます。
   大きいほうは周波数の知らせは届きますが、操作ができません（選ぶと、ページが知らせて切ります）。
4. 同じ COM ポートは 1 つのソフトしか使えません。WSJT-X・HAMLOG・rigctld などが IC-9700 を使っている間はつながりません。

## IC-705 版との違い
- Bluetooth のペアリングはありません（USB でつなぐだけ）。
- バンドは 144／430／1200 MHz の 3 つ。送信パワーの目盛りは、そのバンドの最大出力を 100 % にしています。
  最大出力は機種で違い、無線機からは読めないので、送信パワーの欄の「機種（最大出力）」で選んでください
  （50 W = 日本の IC-9700、20 W = IC-9700S、100 W = 海外版）。
- IC-9700 には ΔTX が無いので、RIT だけです。
- プリアンプは OFF／ON だけです。
- ステップの細かいほうは 10 Hz です（本体の TS OFF。ファインチューニング ON なら本体は 1 Hz）。
- NOTCH は本体と同じく、モードで使えるものだけ切り替わります（SSB・AM は AN と MN、CW・RTTY は MN、FM は AN）。

## 本体で変えたときの表示
本体で設定を変えたときは、ページが順に読むまで表示に出ません。目安: 周波数・RIT の量は約 0.25 秒、モード・CW スピード・送信パワー・帯域幅は約 0.5 秒、
ロック・TS・RIT の ON/OFF・ブレークイン・キーの種類・Function（P.AMP・NOTCH・NB・NR）は約 1 秒。

## exe 版
ブラウザーを使わない Windows のソフト（exe）「CW最小限 IC-9700」もあります（CW に要る機能だけの最小限版）。[ダウンロードと説明](https://github.com/nqf18003/cw-simple-ic9700)

## データの行き先
- 無線機（USB）だけです。インターネットへは何も送りません。外部のスクリプトも読み込みません。
- この端末のブラウザーに覚えるもの: 言語・1 列/2 列・表示する項目・ボーレート・機種・バンドの記憶・定型文・モールス文の入力欄（名前の頭は `ic9700usb.`）。

---

# IC-9700 USB Controller (for CW)

**▶ Open the page: https://nqf18003.github.io/ic9700-usb-controller/**

**⬇ Download (zip for PC, works without internet): https://github.com/nqf18003/ic9700-usb-controller/releases/latest**

A web page that controls an Icom IC-9700 over a USB cable from Chrome or Edge on a PC: frequency, RIT, CW (including sending messages),
RF power, mode, filter, receive functions (P.AMP, NOTCH, NB, NR) and bands (144 / 430 / 1200 MHz). Based on the IC-705 Bluetooth Controller.

> This is a prototype. The version of 2026-11-23 mostly worked with the author's IC-9700. Later fixes have been checked only with "Demo", not with a real radio.
> This is a personal project and is not affiliated with Icom. Use at your own risk. "Send" and the CW presets really transmit.

## Requirements
- **Chrome** or **Edge** on a PC (uses Web Serial). Firefox, Safari and phones are not supported. "Demo" lets you try the screen.

## First-time connection
1. Connect the [USB] port on the rear panel of the IC-9700 to the PC. Install the Icom USB driver first.
2. On the radio: MENU → SET → Connectors → CI-V (all defaults): CI-V Address **A2**, CI-V USB Port **Unlink from [REMOTE]**,
   CI-V USB Baud Rate **Auto** (if fixed, choose the same rate above Connect), CI-V USB Echo Back **OFF**.
3. Press "Connect" and choose a COM port. The IC-9700 shows two ports; choose the **lower number**. The higher one only receives frequency reports and cannot control the radio.
4. Only one program can use a COM port at a time. Close WSJT-X, HAMLOG, rigctld, etc. first.

## Data
- Only the radio (USB). Nothing is sent to the internet. No external scripts.
- Stored only in this browser: language, layout, sections, baud rate, band memories, CW presets and message (keys start with `ic9700usb.`).

## License
MIT License（[LICENSE](LICENSE)）
