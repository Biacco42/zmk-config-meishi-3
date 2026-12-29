# zmk-config-meishi-3

4 キーのワイヤレスマクロパッド「[meishi 3](https://github.com/Biacco42/modulo-meishi-3)」を [ZMK](https://zmk.dev/) で動かすための設定です。GitHub 上でファームウェアをビルドできるので、パソコンに開発環境を入れなくても使えます。

- [組み立てガイド](https://github.com/Biacco42/modulo-meishi-3/blob/main/docs/assembly.md)
- [販売ページ（BOOTH）](https://biacco42.booth.pm/items/9564043)

## 最初のキーマップ

| | SW1 | SW2 | SW3 | SW4 |
|---|---|---|---|---|
| 押す | Ctrl+Z（元に戻す） | Ctrl+X（切り取り） | Ctrl+C（コピー） | Ctrl+V（貼り付け） |
| SW4 を押したまま | 次の接続先 | USB と Bluetooth の切り替え | ペアリングを消す | — |

- SW4 は、短く押すと貼り付け、0.2 秒以上押すと機能の切り替えになります。
- Bluetooth の接続先は 5 台まで登録できます。「次の接続先」で順に切り替えます。
- 「ペアリングを消す」は、今選んでいる接続先だけを消します。つなぎ直すときは、パソコン側の登録も消してください。
- macOS では、`config/meishi3.keymap` の `LC`（Ctrl）を `LG`（Command）に変えてください。

## 使い方

### 1. ビルドする

1. 右上の **Fork** で、このリポジトリを自分のアカウントにコピーします。
2. フォークしたリポジトリの **Actions** タブを開き、ワークフローを有効にします。
3. キーマップを変える場合は、`config/meishi3.keymap` を編集してコミットします。自動でビルドが始まります。そのまま使う場合は、**Actions** →「Build ZMK firmware」→ **Run workflow** で始めます。
4. 終わったら、実行結果の **Artifacts** から `firmware` をダウンロードして展開します。中の `meishi3.uf2` がファームウェアです。

### 2. 書き込む

1. データ通信ができる USB ケーブルで、meishi 3 をパソコンにつなぎます。
2. 開発基板のリセットスイッチを押します。LED が紫に光っている間（約 0.5 秒）に、もう一度押します。`MODULOBOOT` ドライブが現れ、LED が緑になります。
3. `meishi3.uf2` を `MODULOBOOT` にコピーします。LED の点滅が終わると、自動で再起動します。点滅中は USB を抜かないでください。

LED の表示の意味は、[modulo dev board 利用ガイド](https://biacco42.github.io/modulo-dev-board-guide/#flash)にあります。

### 3. Bluetooth でつなぐ

パソコンやスマートフォンの Bluetooth の設定で、「meishi 3」を選びます。USB をつないでいる間は USB に入力されるので、Bluetooth を使う場合は USB を抜くか、SW4 を押したまま SW2 を押して切り替えます。

## キーマップを変える

`config/meishi3.keymap` を編集します。書き方は、ZMK のドキュメントにあります。

- [キーマップの書き方](https://zmk.dev/docs/keymaps)
- [キーコードの一覧](https://zmk.dev/docs/keymaps/list-of-keycodes)

15 分間キーを押さないと、電池の節約のために眠ります。最初に押したキーで起き、つながるまで少し時間がかかります。時間は `config/meishi3.conf` で変えられます（例: `CONFIG_ZMK_IDLE_SLEEP_TIMEOUT=1800000` で 30 分）。

## ファイル

| ファイル | 内容 |
|---|---|
| `config/meishi3.keymap` | キーマップ |
| `config/meishi3.conf` | スリープなどの設定 |
| `config/west.yml` | ZMK と [zmk-component-modulo](https://github.com/Biacco42/zmk-component-modulo) のバージョン |
| `boards/shields/meishi3/` | キーの配線と、電池の電圧 |

`zmk-component-modulo` のバージョンを上げるときは、`config/west.yml` と `.github/workflows/build.yml` の両方を変えます。ZMK の `revision` も、そのバージョンの README の例に合わせます。

## ライセンス

[MIT License](LICENSE)
