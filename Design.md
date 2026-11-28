[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、メソッドの一覧は [[機能|API]] にあります。

## クラス構成

| クラス | 役割 |
|---|---|
| `IO_SMAF` | SMAF ファイル全体。`parse()` と `dump()` |
| `IO_Bit` (別パッケージ) | バイト単位の読み込み |

## データの持ち方

`parse()` の結果は 2 つのプロパティに入ります。

| プロパティ | 内容 |
|---|---|
| `headers` | ファイルチャンクの `ID` (`MMMD`) と `Size` |
| `chunks` | ファイルチャンクの中のチャンクの配列 |

どのチャンクも `ID` (4 文字) と `Size` を持ちます。そのほかのキーはチャンクの種類で決まります。

| チャンク | キー |
|---|---|
| `CNTI` (コンテンツ情報) | `Contents Class`, `Contents Type`, `Contents Code Type`, `Copy Status`, `Copy Counts`。5 バイトより長ければ、残りを `Option` (バイト列のまま) |
| `OPDA` (オプションデータ) | `Chunks`: 中の `Dch*` チャンク |
| `Dch*` | `ID` は `Dch`、4 文字目のバイト値を `CodeType`。`Tags`: タグの配列 (`ID` 2 文字、`Size`、`Data`) |
| `MTR*` (スコアトラック) | `ID` は `MTR`、4 文字目のバイト値を `TrackNumber`。`Format Type`, `Sequence Type`, `Timebase D`, `Timebase G` (どれも 1 バイトの値のまま)、`Channnel Status` (先頭 2 バイトの値)。`Chunks`: 中のチャンク |
| `Mtsq` (シーケンスデータ), `Mtsu` (セットアップデータ) | `Tracks`: イベントの配列 |
| それ以外 (`ATR*`, `GTR*`, `Mtsp` など) | `Data`: 中身のバイト列 |

- `Channnel Status` の綴り (n が 3 つ) は、ソースのとおりです。
- `Tracks` の要素は 1 つのイベントで、`Duration` (Mtsq のみ。前のイベントからの時間) と `event` を持ちます。

| `event` の `Type` | ほかのキー |
|---|---|
| `Note Message` | `GetTime` (次の 1 バイト。ゲートタイム) |
| `Program change` | `Channel` (0〜3), `Value` |
| `Bank Select` | `Channel` (0〜3), `Value` |

## parse の流れ

1. 先頭 8 バイトを、ファイルチャンクの `ID` と `Size` として読みます。
2. 残りから、8 バイト以上残っている間、チャンク (4 バイトの ID、4 バイトのビッグエンディアンのサイズ、中身) を読みます。末尾の 2 バイト (CRC) はこれで読み残されます。
3. ID の先頭 3 文字でチャンクの種類を決めます。
   - `MTR`: 4 バイトのヘッダと 2 バイトの Channel Status を読み、残りの先頭から、英字のバイトまで読み飛ばしてから中のチャンクを読みます。
   - `Mts`: `Mtsq` と `Mtsu` はイベントを読みます。4 バイトの 0 (End of Sequence) か、残りが 4 バイト未満になったところで終わります。
   - `OPDA` は中をチャンクとして、`Dch*` は中をタグとして読みます。
4. Mtsq のイベントは次のように読みます。
   - Duration: 1 バイト。最上位ビットが立っていれば、下位 7 ビットを 8 ビット左にずらし、次の 1 バイトと合わせます。
   - 次の 1 バイトが 0 でなければ `Note Message` で、次の 1 バイトを `GetTime` にします。
   - 0 なら、次の 1 バイトの上位 2 ビットが `Channel`、下位 4 ビットが 0 なら `Program change`、1 なら `Bank Select` で、次の 1 バイトが `Value` です。

ファイルチャンクのサイズと CRC は確かめません。

## ダンプ

`dump()` は `Header:` (ファイルチャンクの ID とサイズ) と `Body:` (チャンク) を、入れ子を字下げして 1 行ずつ表示します。

- タグは 1 行に `ID:ST Size:4 Data:Test` のように表示します。
- イベントは 1 行に `Duration:0 event:{Channel:0 Type:Program change Value:5}` のように表示します。
- `Data` と `Option` は、バイト列をそのまま出力します。

## 既知の制限

- `build()` はありません。読むだけです。
- Mtsq のイベントは Handy Phone Standard の一部だけを解釈します。
  - `Note Message` のチャンネル・オクターブ・音程は取り出しません。
  - 先頭が 0 のイベントで知っているのは Program change と Bank Select だけです。それ以外 (音量、パン、ピッチベンドなど) では `Unknow Event Data#1=0x..` を標準出力に出し、そのチャンクのイベントの読み込みをやめます。それまでのイベントは残ります。
  - 2 バイトのゲートタイムや、`FF` で始まるイベント (nop、エクスクルーシブ) には対応していません。以降の読み方がずれます。
  - 先頭が 0 のイベントの種類は、2 バイト目の下位 4 ビットだけで見分け、ビット 5-4 は見ません。go-smaf は、ビット 5-4 が 3 のときだけ下位 4 ビットを種類とし、0〜2 のときは下位 4 ビットを値とする 2 バイトのイベント (エクスプレッション、ピッチベンド、モジュレーション) として読みます。IO_SMAF はこれを Program change などとして読み (1 バイト多く読むので、以降の読み方がずれます)、または知らないイベントとして止まります。どちらが仕様どおりかは、仕様書で確かめていません。
- Mtsu も Mtsq と同じ読み方 (Duration 無し) をします。エクスクルーシブメッセージとしては読みません。
- Mobile Standard (Format Type 1, 2) には対応していません。Channel Status は 16 バイトありますが、先頭 2 バイトだけを読み、残りは英字のバイトまで読み飛ばします。Channel Status に英字のバイトがあると、そこからチャンクとして読んで IO_Bit_Exception になります。イベントも Handy Phone Standard として読むので、正しくありません。
- ATR (オーディオトラック)、GTR などの中身は解釈せず、`Data` のまま持ちます。
- OPDA の中は Dch チャンクでなければなりません。ffmpeg の mmf 出力のように OPDA に直接テキストが入ったファイルでは、IO_Bit_Exception になります。
- 途中で切れたデータなどでは、IO_Bit_Exception がそのまま投げられます。知らないイベントのメッセージは、ライブラリが標準出力に書きます。
