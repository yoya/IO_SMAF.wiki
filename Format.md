[[Home]] > [[SMAF 形式|Format]]

# SMAF 形式

SMAF (Synthetic music Mobile Application Format、拡張子 .mmf) の中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_SMAF で読みたい人は「レベル 3」から読んでください。
IO_SMAF での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | 着メロを知っている人 | SMAF とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | チャンクの見分け方と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | CNTI、OPDA、スコアトラック、イベント |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、形式の種類、落とし穴、安全、道具 |

YAMAHA の SMAF の仕様書は、今はインターネットで読めません。このページのチャンクの並びは、IO_SMAF のソースと、第三者の実装 (Go の [go-smaf](https://github.com/but80/go-smaf) と ffmpeg の mmf 出力) で確かめたものです。仕様書で確かめていない点は、そう書いています。

例に使う `test.mmf` は、曲名などのタグと、音色・バンクの設定と 2 つの音だけのスコアトラックを、上の実装どおりに合成した 97 バイトのファイルです。

# レベル 1: 入門

## SMAF とは

SMAF は、YAMAHA が携帯電話などの機器向けに作った、着メロ・音楽データの形式です。YAMAHA の音源 LSI (MA-1, MA-2, MA-3, MA-5, MA-7) が、このデータを鳴らします。
日本では J-PHONE (後の Vodafone、SoftBank) や au の携帯電話の着メロに使われました。i モードの着メロの MFi ([IO_MFi の Format](https://github.com/yoya/IO_MFi/wiki/Format)) とは別の形式です。

楽譜のような演奏データ (スコアトラック) のほか、録音した音 (オーディオトラック、ADPCM) や、画像などを入れるトラックもあります。

## 全体の形

SMAF は、ファイル全体を包む `MMMD` チャンクの中に、いくつかのチャンクが並んだものです。最後に 2 バイトの CRC が付きます。

![SMAF ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_SMAF/images/smaf-overview.svg)

1. **CNTI**: コンテンツ情報 (どんな種類のデータか、文字コード、コピーしてよいか)。
2. **OPDA**: 曲名や作者などのタグ (なくてもよい)。
3. **MTR\***: スコアトラック。演奏のイベントの列 (`Mtsq`) などを中に持ちます。
4. **ATR\***: オーディオトラック (録音した音)。そのほか `GTR` などのトラックもあります。
5. **CRC**: ファイルの壊れを調べる 2 バイト。

# レベル 2: 基礎

## チャンクの見分け方

どのチャンクも「4 文字の ID」「4 バイトの大きさ」「中身」の順です。大きさには 8 バイトのヘッダを含みません。
トラックのチャンクは、ID の 4 文字目が文字ではなくトラック番号 (`MTR` + 0x00 など) です。

| ID | 中身 |
|---|---|
| `MMMD` | ファイル全体。大きさは最後の CRC 2 バイトを含む |
| `CNTI` | コンテンツ情報 |
| `OPDA` | オプションデータ。中に `Dch*` チャンク (4 文字目が文字コード) |
| `MTR*` | スコアトラック。中に `Mtsu` (セットアップ)、`Mtsq` (シーケンス)、`Mtsp` などのチャンク |
| `ATR*` | オーディオトラック |

## 数はビッグエンディアン

大きさなどの数は、上の桁のバイトが先に来ます (ビッグエンディアン)。たとえば `00 00 00 59` は 89 です。

## 実際のバイト列

`test.mmf` を `xxd` で見ると、こうなっています。

```
00000000: 4d4d 4d44 0000 0059 434e 5449 0000 0005  MMMD...YCNTI....
00000010: 0000 0000 004f 5044 4100 0000 1a44 6368  .....OPDA....Dch
00000020: 0000 0000 1253 5400 0454 6573 7453 5700  .....ST..TestSW.
00000030: 0641 7574 686f 724d 5452 0000 0000 2000  .AuthorMTR.... .
00000040: 0002 0200 004d 7473 7100 0000 1200 0030  .....Mtsq......0
00000050: 0500 0031 0200 1130 3052 3000 0000 0024  ...1...00R0....$
00000060: 8e                                       .
```

- 0 バイト目の `MMMD` の大きさ `00 00 00 59` (89) は、ファイル全体 (97) から 8 を引いたもので、最後の CRC を含みます。
- 8 バイト目から `CNTI` (大きさ 5)、21 (0x15) バイト目から `OPDA` (大きさ 26)、55 (0x37) バイト目から `MTR` (トラック 0、大きさ 32) です。
- `OPDA` の中の `Dch` + 0x00 の中身は「2 文字のタグ、2 バイトの長さ、値」の繰り返しで、`ST` (4) `Test`、`SW` (6) `Author` です。
- 最後の 2 バイト `24 8e` が CRC です。

## IO_SMAF で見る

`sample/smafdump.php` は、チャンクの入れ子を字下げして表示します ([[利用方|Usage]])。

```
% php sample/smafdump.php test.mmf
Header:
  ID:MMMD
  Size:89
Body:
  ID:CNTI
  Size:5
  Contents Class:0
  Contents Type:0
  Contents Code Type:0
  Copy Status:0
  Copy Counts:0
  ID:OPDA
  Size:26
  Chunks:
    ID:Dch
    CodeType:0
    Size:18
    Tags:
      ID:ST Size:4 Data:Test 
      ID:SW Size:6 Data:Author 
  ID:MTR
  TrackNumber:0
  Size:32
  Format Type:0
  Sequence Type:0
  Timebase D:2
  Timebase G:2
  Channnel Status:0
  Chunks:
    ID:Mtsq
    Size:18
    Tracks:
      Duration:0 event:{Channel:0 Type:Program change Value:5} 
      Duration:0 event:{Channel:0 Type:Bank Select Value:2} 
      Duration:0 event:{Type:Note Message GetTime:48} 
      Duration:48 event:{Type:Note Message GetTime:48} 
```

# レベル 3: 詳細

## CNTI (コンテンツ情報)

| 位置 | 大きさ | 内容 | IO_SMAF のキー |
|---|---|---|---|
| 0 | 1 | コンテンツの分類 | `Contents Class` |
| 1 | 1 | コンテンツの種類 | `Contents Type` |
| 2 | 1 | 文字コードの種類 | `Contents Code Type` |
| 3 | 1 | コピーの可否 | `Copy Status` |
| 4 | 1 | コピーの回数 | `Copy Counts` |
| 5〜 | | 残り (タグなど) | `Option` (バイト列のまま) |

各値の意味 (どの値が何の種類か) は、仕様書で確かめていません。

## OPDA と Dch (タグ)

`OPDA` の中は `Dch` + 文字コード (1 バイト) のチャンクで、その中身が「タグ (2 文字)、長さ (2 バイト)、値」の繰り返しです。
go-smaf は、文字コード 0 のタグの値を Shift_JIS として読み、次のタグを知っています。

| タグ | 内容 (go-smaf での名前) |
|---|---|
| `ST` | 曲名 (Title) |
| `AN` | アーティスト (Artist) |
| `WW` | 作詞 (LyricWriter) |
| `SW` | 作曲 (Composer) |
| `AW` | 編曲 (Arranger) |
| `CR` | 著作権 (Copyright) |
| `CD` / `UD` | 作成日 / 更新日 |
| `VN`, `CN`, `CA` | ベンダー、キャリア、カテゴリ |

IO_SMAF は、`Dch` の `CodeType` と、タグごとの `ID`, `Size`, `Data` (バイト列のまま) を持ちます。

## スコアトラック (MTR)

![MTR チャンクの先頭と Mtsq](https://raw.githubusercontent.com/wiki/yoya/IO_SMAF/images/smaf-mtr.svg)

| 位置 (中身の先頭から) | 大きさ | 内容 | IO_SMAF のキー |
|---|---|---|---|
| ID の 4 文字目 | 1 | トラック番号 | `TrackNumber` |
| 0 | 1 | 形式 (0 Handy Phone Standard、1 Mobile Standard 圧縮あり、2 圧縮なし) | `Format Type` |
| 1 | 1 | シーケンスの種類 | `Sequence Type` |
| 2 | 1 | 間隔 (Duration) の時間の単位 | `Timebase D` |
| 3 | 1 | 音の長さ (ゲートタイム) の時間の単位 | `Timebase G` |
| 4 | 2 または 16 | チャンネルの状態 (Handy Phone Standard は 2 バイトで 4 チャンネル分、Mobile Standard は 16 バイト) | `Channnel Status` (先頭 2 バイトの値。キーの綴りはソースのまま) |
| その後 | | 中のチャンク (`Mtsu`, `Mtsq`, `Mtsp` など) | `Chunks` |

go-smaf は、時間の単位の値を 0x00 = 1、0x01 = 2、0x02 = 4、0x03 = 5、0x10 = 10、0x11 = 20、0x12 = 40、0x13 = 50 ミリ秒として読みます。`test.mmf` の 2 は 4 ミリ秒です。

## Mtsq (シーケンスデータ)

`Mtsq` の中身は「間隔 (Duration)」「イベント」の繰り返しで、`00 00 00 00` で終わります。

- **間隔**: 1 バイト。最上位ビットが 1 なら 2 バイト。IO_SMAF は「下位 7 ビット × 256 + 次のバイト」と読みます (go-smaf は別の計算をします。どちらが仕様どおりかは未確認)。
- **イベント**: Handy Phone Standard では、先頭バイトが 0 でなければ音、0 なら制御です。

![Handy Phone Standard のイベントのビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_SMAF/images/smaf-event.svg)

| イベント | バイト列 | IO_SMAF の `event` |
|---|---|---|
| 音 | 1 バイト (チャンネル 2 ビット・オクターブ 2 ビット・音程 4 ビット) + ゲートタイム | `Type: Note Message`, `GetTime` (ゲートタイム 1 バイト。チャンネルなどは取り出さない) |
| 音色 | `00`, チャンネル (上位 2 ビット)・`11` (ビット 5-4)・種類 0, 値 | `Type: Program change`, `Channel`, `Value` |
| バンク | `00`, チャンネル・`11`・種類 1, 値 | `Type: Bank Select`, `Channel`, `Value` |
| そのほかの制御 | `00`, チャンネル・`11`・種類 2〜, 値 | 読まない (メッセージを出して、そのチャンクの読み込みをやめる) |
| 短い制御 | `00`, チャンネル・ビット 5-4 が `00`〜`10` (エクスプレッション、ピッチベンド、モジュレーション)・値 4 ビット | 区別しない (下位 4 ビットを種類として読み違える。[[設計|Design]] の「既知の制限」) |
| NOP・エクスクルーシブ | `ff 00`、`ff f0 ...` | 読まない |

ビットの割り当ては go-smaf の読み方によるもので、仕様書では確かめていません。

# レベル 4: 実務

## 読み方

1. 先頭が `MMMD` であることと、大きさがファイルの大きさ − 8 と合うことを確かめます。
2. ファイルの最後の 2 バイトを除いた全体の CRC を計算し、最後の 2 バイトと比べます。go-smaf は CRC-16 (多項式 0x1021、初期値 0xFFFF、最後に反転) で計算します。
3. 中のチャンクを順に読みます。知らない ID のチャンクは大きさの分読み飛ばします。
4. `MTR*` では、まず形式 (Format Type) を見ます。チャンネルの状態の大きさも、イベントの読み方も、形式で変わります。

IO_SMAF は、大きさと CRC を確かめずに中のチャンクを読みます ([[設計|Design]] の「parse の流れ」)。

## 形式の種類

| 形式 | 名前 | 中身 |
|---|---|---|
| 0 | Handy Phone Standard | 4 チャンネル。上の表の短いイベント |
| 1 | Mobile Standard (圧縮あり) | 16 チャンネル。MIDI に近いイベントを圧縮したもの |
| 2 | Mobile Standard (圧縮なし) | 16 チャンネル。MIDI に近いイベント |

IO_SMAF は形式 0 のイベントの一部だけを読みます。形式 1, 2 のファイルも形式 0 として読むので、イベントは正しくありません。

## よくある落とし穴

- **大きさに CRC が入る**: `MMMD` の大きさは CRC の 2 バイトを含みます。中のチャンクを「大きさの分」読むと、最後の 2 バイトが余ります。
- **トラック番号入りの ID**: `MTR`, `ATR`, `Dch` などは 4 文字目が文字ではありません。4 文字の ID で比べると見落とします。IO_SMAF は先頭 3 文字で見分けます。
- **ffmpeg の出力**: ffmpeg の mmf 出力 (`ffmpeg -i in.wav -f mmf out.mmf`) は、`OPDA` の中に `Dch` を置かず、直接 `VN:Lavf...,` のような文字列を入れます。IO_SMAF はこれを読めず、IO_Bit の例外で止まります。この形が仕様どおりかは未確認です。
- **文字コード**: タグの値の文字コードは `Dch` の 4 文字目 (コードの種類) で決まります。日本の着メロでは Shift_JIS が多くあります。
- **機種ごとの違い**: 音源 LSI ごとに鳴らせる音の数や音色が違います。

## 安全

SMAF を読むプログラムでは、次の点に気を付けます。

- **大きさを信用しない**: チャンクやタグの大きさが、親のチャンクやファイルの残りより大きいことがあります。
- **入れ子の外を読まない**: 中のチャンクやタグを読むときは、親のチャンクの大きさを超えないようにします。
- **終わりの無いシーケンス**: `00 00 00 00` が無い `Mtsq` があります。チャンクの大きさで止めます。

## 道具

| 道具 | 使い方 |
|---|---|
| `xxd file.mmf` | バイト列をそのまま見る |
| `ffmpeg -i file.mmf out.wav` | ADPCM のオーディオトラックだけの SMAF を WAV にする |
| `php sample/smafdump.php file.mmf` | IO_SMAF でチャンクの入れ子とタグ、イベントを出す (`-f file.mmf -h` でバイト列も) |
| `php sample/smafrebuild.php -f file.mmf -c` | IO_SMAF で作り直し、CRC を計算し直す |

## IO_SMAF でどこまで読めるか

`MMMD` の中のチャンク、`CNTI` の 5 つの値、`OPDA` の `Dch` のタグ、`MTR` のヘッダと、Handy Phone Standard の `Mtsq` の一部のイベント (音、音色、バンク) を読みます。
オーディオトラック (`ATR`) などは中身をバイト列のまま持ちます。配列を書き換えて作り直すこと (build) もでき、そのとき CRC を計算し直せます。
そのほかの制限は [[設計|Design]] の「既知の制限」にあります。

## 奇数長チャンクと MMMD の末尾 CRC

`handy.mmf` は、OPDA/Dch の奇数長タグ、奇数長の ATR チャンク、未知の奇数長トップレベルチャンクを同居させている。チャンク先頭を p、payload 長を n とすると、次は `p + 8 + n`。RIFF と同じ感覚で偶数位置へ切り上げると、次の識別子の先頭を 1 バイト落とす。

外側の `MMMD` の size は末尾 CRC の 2 バイトまで含む。下位チャンクを走査する範囲と CRC フィールドを切り分けると、最後の 2 バイトを次のチャンクヘッダと誤読せずに済む。

[テストデータ生成コード](https://github.com/yoya/IO_SMAF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_SMAF/blob/master/tests/run.php)

## 仕様

- YAMAHA の SMAF の仕様書 (以前は YAMAHA のサイトで公開されていたが、今は読めない)
- [go-smaf](https://github.com/but80/go-smaf) (Go による SMAF のパーサ。このページの多くはこれで確かめた)
- [application/vnd.smaf](https://www.iana.org/assignments/media-types/application/vnd.smaf) (IANA のメディアタイプの登録)
- https://pwiki.awm.jp/~yoya/?SMAF
