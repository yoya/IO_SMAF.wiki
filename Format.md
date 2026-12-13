[[Home]] > [[SMAF 形式|Format]]

# SMAF 形式

SMAF (Synthetic music Mobile Application Format、拡張子 .mmf) の中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_SMAF で読みたい人は「レベル 3」から読んでください。
IO_SMAF での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | 着メロを知っている人 | SMAF とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | チャンクの見分け方と、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | チャンク ID の全一覧、CNTI の値、タグの全一覧、スコアトラック、イベントの全一覧、オーディオトラック、特別な値 |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、形式の種類、落とし穴、実装の違い、安全、道具、うんちく |

YAMAHA の SMAF の仕様書 (全文) は、今はインターネットで読めません。YAMAHA が公開していた「仕様概要」のページは Wayback Machine に残っていて、チャンクの種類と欄の名前はそこで確かめました。値の割り当てやビット配置は、IO_SMAF のソースと第三者の実装 (Go の [go-smaf](https://github.com/but80/go-smaf)、Java の [vavi-sound](https://github.com/umjammer/vavi-sound)、ffmpeg の `libavformat/mmf.c`) で確かめたものです。go-smaf と vavi-sound は YAMAHA の実装ではありません。どこから取ったかは、そのつど書いています。

例に使う `test.mmf` は、曲名などのタグと、音色・バンクの設定と 2 つの音だけのスコアトラックを、上の実装どおりに合成した 97 バイトのファイルです。

# レベル 1: 入門

## SMAF とは

SMAF は、YAMAHA が携帯電話などの機器向けに作った、着メロ・音楽データの形式です。YAMAHA の音源 LSI (MA-1, MA-2, MA-3, MA-5, MA-7) が、このデータを鳴らします。同時に鳴らせる音の数は、それぞれ 4, 16, 40, 64, 128 です (YAMAHA の SMAF サイト)。
日本では J-PHONE (後の Vodafone、SoftBank) や au の携帯電話の着メロに使われました。i モードの着メロの MFi ([IO_MFi の Format](https://github.com/yoya/IO_MFi/wiki/Format)) とは別の形式です。

楽譜のような演奏データ (スコアトラック) のほか、録音した音 (オーディオトラック、ADPCM) や、画像などを入れるトラックもあります。

## 全体の形

SMAF は、ファイル全体を包む `MMMD` チャンクの中に、いくつかのチャンクを並べたものです。最後に 2 バイトの CRC が付きます。

![SMAF ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_SMAF/images/smaf-overview.svg)

1. `CNTI`: コンテンツ情報 (どんな種類のデータか、文字コード、コピーしてよいか)。
2. `OPDA`: 曲名や作者などのタグ (なくてもよい)。
3. `MTR*`: スコアトラック。演奏のイベントの列 (`Mtsq`) などを中に持ちます。
4. `ATR*`: オーディオトラック (録音した音)。そのほか `GTR` などのトラックもあります。
5. CRC: ファイルの壊れを調べる 2 バイト。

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

`test.mmf` を `xxd` で見た結果です。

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

## チャンク ID の全一覧

![SMAF のチャンクの入れ子](https://raw.githubusercontent.com/wiki/yoya/IO_SMAF/images/smaf-chunk-tree.svg)

ID はどれも 4 バイトの ASCII (FourCC) です。`*` の付いたものは 4 文字目が文字ではなく番号です。出典の Y は YAMAHA の仕様概要、G は go-smaf、V は vavi-sound、F は ffmpeg です。Y は名前だけで ID を書いていないので、ID は G, V, F から取りました。

| ID | 親 | 仕様概要の名前 | 中身 | 出典 | IO_SMAF |
|---|---|---|---|---|---|
| `MMMD` | (ファイル) | File Chunk | チャンク列と末尾の CRC 2 バイト | Y, G, V, F | ヘッダだけ。大きさも CRC も確かめない |
| `CNTI` | `MMMD` | Contents Info Chunk | 5 バイトの欄と Option。必須で、必ず先頭 | Y, G, V, F | 5 つの値と `Option` |
| `OPDA` | `MMMD` | Optional Data Chunk | `Dch*` の列 | Y, G, V, F | 子のチャンクを読む |
| `Dch*` | `OPDA` | Data Chunk | 4 文字目が文字コード。タグの列 | Y, G, V | タグを読む |
| `MTR*` | `MMMD` | Score Track Chunk | 4 文字目がトラック番号。ヘッダと子のチャンク | Y, G, V, F | ヘッダと子のチャンクを読む |
| `MspI` | `MTR*` | Seek & Phrase Info Chunk | シークとフレーズの情報 (任意) | Y, G, V | バイト列のまま |
| `Mtsu` | `MTR*` | Setup Data Chunk | 音色やエフェクトの設定。エクスクルーシブ `f0 ... f7` の列 (任意) | Y, G, V | イベント列として読む |
| `Mtsq` | `MTR*` | Sequence Data Chunk | 演奏のイベント列 (必須) | Y, G, V | イベント列として読む |
| `Mtsp` | `MTR*` | Stream PCM Data Chunk | ストリーム PCM の波形。Mobile Standard だけ (任意) | Y, V | バイト列のまま |
| `Mwa*` | `Mtsp` | | ストリーム PCM の波形 1 つ。4 文字目が番号 | V | (親ごとバイト列) |
| `ATR*` | `MMMD` | PCM Audio Track Chunk | ヘッダと子のチャンク | Y, V, F | バイト列のまま |
| `AspI` | `ATR*` | Seek & Phrase Info Chunk | (任意) | Y, V, F | (親ごとバイト列) |
| `Atsu` | `ATR*` | Setup Data Chunk | (任意) | Y, V | (親ごとバイト列) |
| `Atsq` | `ATR*` | Sequence Data Chunk | オーディオのイベント列 (必須) | Y, V, F | (親ごとバイト列) |
| `Awa*` | `ATR*` | Wave Data Chunk | 波形。4 文字目が波形番号で、最大 255 個 | Y, V, F | (親ごとバイト列) |
| `GTR*` | `MMMD` | Graphics Track Chunk | 表示のシーケンス (テキスト、画像) | Y, G, V | トラック番号だけ取り、中身はバイト列 |
| `Gtsu` | `GTR*` | Setup Data Chunk | 必須。中に `Gdpd` (表示パラメータ) と `Gcpd` (カラーパレット) | Y, V | (親ごとバイト列) |
| `Gsq*` | `GTR*` | Sequence Data Chunk | 1 個以上 | Y, V | (親ごとバイト列) |
| `Gftd` | `GTR*` | Font Data Chunk | 外字のビットマップ (任意、最大 1 個) | Y, V | (親ごとバイト列) |
| `Gimd` | `GTR*` | Image Data Chunk | 中に `Gig*` (JPEG、PNG など)、`Gbm*` (2 値画像)、`Gln*` (SMAF の外にある画像の指定) (任意、最大 1 個) | Y, V | (親ごとバイト列) |
| `MSTR` | `MMMD` | Master Track Chunk | 出力機器を持たないトラック。コード名、調号、拍子、テンポ、小節線など | Y, V | バイト列のまま |
| `Mssq` | `MSTR` | Sequence Data Chunk | | Y, V | (親ごとバイト列) |
| `MMMG` | `MMMD` | (仕様概要に無い) | 中に `VOIC` (音色)、`SEQU` (シーケンス)、`EXVO` (エクスクルーシブの音色)、`EXWV` (波形、V) | G, V | バイト列のまま |

仕様概要は、HV Data Chunk (Mobile Standard の `MTR*` の中、HV 発音用のスクリプトと音色) も挙げていますが、ID は分かりませんでした。

仕様概要の決まりは次のとおりです。

- `MMMD` の中のチャンク列は、必ず `CNTI` で始まり、その後に 1 個以上のトラックが続きます。
- 同じ ID のチャンクを 2 つ置いてはいけません。トラックの ID の 4 文字目が番号なのは、このためです。
- トラックの数や並び順は仕様では決めず、運用の決まりで別に決めます。

## CNTI (コンテンツ情報)

| 位置 | 大きさ | 内容 | IO_SMAF のキー |
|---|---|---|---|
| 0 | 1 | コンテンツの分類 | `Contents Class` |
| 1 | 1 | コンテンツの種類 | `Contents Type` |
| 2 | 1 | 文字コードの種類 | `Contents Code Type` |
| 3 | 1 | コピーの可否 | `Copy Status` |
| 4 | 1 | コピーの回数 | `Copy Counts` |
| 5〜 | | 残り (タグなど) | `Option` (バイト列のまま) |

![CNTI の中身と Copy Status のビット](https://raw.githubusercontent.com/wiki/yoya/IO_SMAF/images/smaf-cnti.svg)

仕様概要は、5 つの欄をどれも必須とし、役割だけを書いています (Class はベンダー ID などで、PDA など将来の機器と区別するため、Type は着信メロディ・カラオケ・CM などの種類、Code Type は文字コード、Copy Status は転送や保存の可否、Copy Counts はコピーの回数)。値の割り当ては vavi-sound のソースの注記によるものです。

| 欄 | 値 | 意味 |
|---|---|---|
| Contents Class | `00` | YAMAHA |
| Contents Type | `00`〜`0f`, `30`〜`33` | 着信メロディ |
| | `10`〜`1f`, `40`〜`42` | カラオケ |
| | `20`〜`2f`, `50`〜`53` | CM |
| | ほか | 予約 |
| Copy Status | bit0 | 1 なら転送できない |
| | bit1 | 1 なら保存できない |
| | bit2 | 1 なら編集できない |
| | bit7〜3 | 予約。1 で埋める |
| Copy Counts | `00`〜`fe` | コピー・移動の回数。そのたびに 1 増やす |
| | `ff` | 255 回以上 |

Contents Code Type (文字コード) の値は次のとおりです (vavi-sound の `language.properties`)。仕様概要は「日本語、英語、韓国語、Unicode などの文字コード体系」とだけ書いています。`Dch*` の 4 文字目も同じ値を使います。vavi-sound の中でも、`ContentsInfoChunk` の注記は `26`〜`ff` を予約とし、`language.properties` は `ff` をバイナリとしていて、食い違っています。

| 値 | 文字コード | 言語 |
|---|---|---|
| `00` | Shift_JIS | 日本語 |
| `01` | ISO 8859-1 (Latin-1) | 英語、フランス語、ドイツ語、イタリア語、スペイン語、ポルトガル語 |
| `02` | EUC-KR | 韓国語 |
| `03` | HZ-GB-2312 | 中国語 (簡体字) |
| `04` | Big5 | 中国語 (繁体字) |
| `05` | KOI8-R | ロシア語など |
| `06` | TCVN-5773:1993 | ベトナム語 |
| `07`〜`1f` | 予約 | |
| `20`〜`25` | UCS-2, UCS-4, UTF-7, UTF-8, UTF-16, UTF-32 | Unicode |
| `26`〜`fe` | 予約 | |
| `ff` | バイナリ (Octet Stream) | |

Option (6 バイト目から) は、「タグ 2 文字、`:` (0x3a)、値、`,` (0x2c)」の繰り返しです。値の中の `,` は `\,`、`\` は `\\` と書きます (バックスラッシュ 0x5c によるエスケープ。ほかの文字の前の `\` は無視します)。区切りを見分けられない文字コードのときは、Option には書かず、`OPDA` に書きます (vavi-sound)。`tests/data/handy.mmf` の `CNTI` は `00 32 01 03 02` の後に Option `VN:test,` を持ちます。

```
% php sample/smafdump.php -f tests/data/handy.mmf -h
(略)
  ID:CNTI
  Size:13
  Contents Class:0
  Contents Type:50
  Contents Code Type:1
  Copy Status:3
  Copy Counts:2
  Option:VN:test,
0x00000000                           43 4e 54 49 00 00 00 0d          CNTI    
0x00000010  00 32 01 03 02 56 4e 3a  74 65 73 74 2c            2   VN:test,
```

Type `32` は着信メロディ、Code Type `01` は Latin-1、Copy Status `03` は「転送も保存もできない」です。予約ビットが 0 なのは、テスト用に合成したデータだからです。IO_SMAF は Option を分解せず、バイト列のまま持ちます。

## OPDA と Dch (タグ)

`OPDA` の中は `Dch` + 文字コード (1 バイト) のチャンクで、その中身が「タグ (2 文字)、長さ (2 バイト、ビッグエンディアン)、値」の繰り返しです。`CNTI` の Option と違い、長さを持つので区切り文字もエスケープも要りません。
仕様概要は、曲名などは必ずしも表示に使うものではなく、個々のデータを見分けるのに使う、としています。

タグの全一覧です。日本語の名前と並びは仕様概要のとおりで、2 文字のタグと予約のタグは vavi-sound の `tag.properties` から取りました (同じ並びです)。go-smaf が読むのは `VN` から `VC` までです。

| タグ | 内容 | go-smaf |
|---|---|---|
| `VN` | ベンダー名 | 読む |
| `CN` | キャリア名 | 読む |
| `CA` | カテゴリー名 | 読む |
| `ST` | 曲名 | 読む |
| `AN` | アーティスト名 | 読む |
| `WW` | 作詞 | 読む |
| `SW` | 作曲 | 読む |
| `AW` | 編曲 | 読む |
| `CR` | 著作権 (Copyright) | 読む |
| `GR` | 管理者団体名 | 読む |
| `MI` | 管理情報 | 読む |
| `CD` | 作成日時 | 読む |
| `UD` | 更新日時 | 読む |
| `ES` | 編集後ステータス | 読む |
| `VC` | vCard | 読む |
| `IC` | 絵の創作者 | |
| `IR` | 絵の著作権者 | |
| `IP` | 絵の編集者 | |
| `TR` | テキストの著作権者 | |
| `TP` | テキストの編集者 | |
| `GP` | コンテンツ全体の編集者 | |
| `VE`, `CE`, `UI`, `OW`, `A0`, `A1`, `A2` | 予約 | |

go-smaf は、`Dch` の文字コードが 0 のときだけタグを Shift_JIS として読みます。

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

go-smaf は、時間の単位の値を 0x00 = 1、0x01 = 2、0x02 = 4、0x03 = 5、0x10 = 10、0x11 = 20、0x12 = 40、0x13 = 50 ミリ秒として読みます。表に無い値は 2 ミリ秒とみなします。`test.mmf` の 2 は 4 ミリ秒です。

SMAF の時間はミリ秒の実時間で、テンポという考え方がありません。仕様概要は、再生速度変更の概念はあるがテンポ変更の概念は無く、実時間表現なので時間分解能は固定、としています。1 拍が何ミリ秒かは、変換するときに決めて Duration に焼き込みます。

| 欄 | 値 | 意味 |
|---|---|---|
| Format Type | `00` | Handy Phone Standard。仕様概要は、数世代にわたる携帯電話にスケーラブルに対応することを主眼にした形、としている |
| | `01` | Mobile Standard (圧縮あり)。`Mtsq` の中身がハフマン符号で圧縮されている (go-smaf) |
| | `02` | Mobile Standard (圧縮なし)。仕様概要は、MIDI データに近い表現まで扱える形、としている |
| Sequence Type | `00` | Stream Sequence。1 つの続いたシーケンス |
| | `01` | Sub-sequence。複数のフレーズデータを続けて書いたもの |

![トラックのヘッダの中のビット欄](https://raw.githubusercontent.com/wiki/yoya/IO_SMAF/images/smaf-channel-status.svg)

チャンネルの状態 (Channel Status) は、チャンネルごとのキーコントロール、バイブレーションや LED との連動、チャンネルの種類 (0 指定なし、1 メロディ、2 メロディ以外、3 リズム) を持ちます (go-smaf)。仕様概要も、シーケンスに LED やバイブレーションを同期させるかをここで指定する、と書いています。Handy Phone Standard は 1 チャンネル 4 ビットで 2 バイト、Mobile Standard は 1 チャンネル 1 バイトで 16 バイトです。

IO_SMAF は先頭 2 バイトだけを `Channnel Status` に入れ、残りは「次に英字が現れる所まで」を読み飛ばします。Mobile Standard の 16 バイトを、形式を見ずに飛ばすための近道です。チャンネルの状態のバイトが英字 (0x41〜0x5a, 0x61〜0x7a) だと、そこを子のチャンクの始まりと取り違えます。

## Mtsq (シーケンスデータ)

`Mtsq` の中身は「間隔 (Duration)」「イベント」の繰り返しで、`00 00 00 00` で終わります。

- 間隔: 1 バイト。最上位ビットが 1 なら 2 バイト。IO_SMAF は「下位 7 ビット × 256 + 次のバイト」と読みます (go-smaf は別の計算をします。どちらが仕様どおりかは未確認)。
- イベント: Handy Phone Standard では、先頭バイトが 0 でなければ音、0 なら制御です。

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

### Handy Phone Standard のイベントの全一覧

| 先頭 | 2 バイト目 | 意味 | 続くもの |
|---|---|---|---|
| `01`〜`fe` (0 でも `ff` でもない) | | 音。bit7-6 チャンネル、bit5-4 オクターブ、bit3-0 音程。ノート番号は (オクターブ + 3) × 12 + 音程 | ゲートタイム (1〜2 バイト) |
| `00` | bit5-4 が `00` | エクスプレッション (短い形)。下位 4 ビットを表で 0〜127 に引く | なし |
| `00` | bit5-4 が `01` | ピッチベンド (短い形)。下位 4 ビット × 8 − 64 | なし |
| `00` | bit5-4 が `10` | モジュレーション (短い形)。下位 4 ビットを表で引く | なし |
| `00` | bit5-4 が `11`、下位 4 ビットが 0 | 音色 (プログラムチェンジ) | 値 1 バイト |
| `00` | 同 1 | バンク選択 | 値 1 バイト |
| `00` | 同 2 | オクターブシフト。`80` 以上は下げる | 値 1 バイト |
| `00` | 同 3 | モジュレーション | 値 1 バイト |
| `00` | 同 4 | ピッチベンド (64 が中央) | 値 1 バイト |
| `00` | 同 7 | ボリューム | 値 1 バイト |
| `00` | 同 10 | パン | 値 1 バイト |
| `00` | 同 11 | エクスプレッション | 値 1 バイト |
| `00` | 同 5, 6, 8, 9, 12〜15 | go-smaf は知らない | |
| `ff` | `00` | NOP | なし |
| `ff` | `f0` | エクスクルーシブ | 長さ 1〜2 バイト、中身、`f7` |
| `00 00 00 00` | | シーケンスの終わり (EOS) | |

2 バイト目の bit7-6 はチャンネルです。短い形のエクスプレッションの表は `00 00 1f 27 2f 37 3f 47 4f 57 5f 67 6f 77 7f 7f`、モジュレーションの表は `00 00 08 10 18 20 28 30 38 40 48 50 60 70 7f 7f` です (go-smaf)。

### Mobile Standard のイベントの全一覧 (go-smaf)

MIDI のチャンネルメッセージに似ていますが、ノートオフがありません。

| 先頭 | 意味 | 続くもの |
|---|---|---|
| `8n` | 音 (ベロシティはそのチャンネルの前の値) | ノート番号 1、ゲートタイム (可変長) |
| `9n` | 音 (ベロシティつき) | ノート番号 1、ベロシティ 1、ゲートタイム (可変長) |
| `Bn` | コントロールチェンジ | 番号 1、値 1 |
| `Cn` | プログラムチェンジ | 値 1 |
| `En` | ピッチベンド | 2 バイト (7 ビットずつ、下位が先) |
| `f0` | エクスクルーシブ | 長さ (可変長)、中身、`f7` |
| `ff 00` | NOP | |
| `ff 2f 00` | シーケンスの終わり (EOS) | |

`n` はチャンネル (0〜15) です。Duration とゲートタイムは、最上位ビットが続きの印の可変長整数 (MIDI の可変長数値と同じ形) です。Handy Phone Standard の 2 バイトの Duration だけは、go-smaf の計算が「(1 バイト目の下位 7 ビット << 7) + 0x80」と 2 バイト目の OR で、IO_SMAF の「下位 7 ビット × 256 + 2 バイト目」と違います。

`Mtsu` の中は、go-smaf では `f0` で始まるエクスクルーシブの列 (前に `ff` があれば読み飛ばす) です。go-smaf は、中身が `43 79 06 7f 01` または `43 79 07 7f 01` で始まるものを YAMAHA の FM 音色 (VM3/VM5) として読みます。IO_SMAF は `Mtsu` を Duration の無いイベント列として読むので、本物のエクスクルーシブは「知らない制御」になります。

## オーディオトラック (ATR)

仕様概要によれば、`ATR*` のヘッダは Format Type、Sequence Type、Wave Type、TimeBase_D、TimeBase_G で、Format Type は Handy Phone Standard だけが定義されています。Wave Type はチャンネル数、形式、サンプリング周波数、ベースビットを表します。ffmpeg は次の 6 バイトとして読み書きします。

| 位置 | 内容 |
|---|---|
| 0 | Format Type |
| 1 | Sequence Type |
| 2 | Wave Type。bit7 がチャンネル (0 モノラル、1 ステレオ)、bit6-4 が形式 (ffmpeg は 1 を書き、YAMAHA の ADPCM として読む)、bit3-0 がサンプリング周波数 (0 4000、1 8000、2 11025、3 22050、4 44100 Hz) |
| 3 | Wave Base Bit |
| 4 | TimeBase_D |
| 5 | TimeBase_G |

その後に `AspI`、`Atsu`、`Atsq`、`Awa*` が続きます。ffmpeg は `Awa*` の中身を 4 ビットの YAMAHA ADPCM としてそのまま流します。ffmpeg が書く `Atsq` は、Duration 0 で「波形 1 を鳴らす」イベント (1 バイト `(ステレオ << 6) | 1` とゲートタイム)、NOP (`ff 00`)、EOS (`00 00 00 00`) の 3 つです。

## グラフィックトラックとマスタートラック

仕様概要によれば、`GTR*` は表示機器に描くシーケンスです。表示機器は 1 種類しか想定していないので、解説はグラフィックトラックを最大 1 個として書かれています。仮想プレーンは最大 256 枚まで書けますが、解説は 3 プレーン (うち 1 枚は背景色だけ) を前提にしています。テキストやビットマップ、JPEG・PNG の画像を、時間に合わせて出したり消したりします。`MSTR` は対応する出力機器を持たないトラックで、コード名 (XF 形式に準拠)、調号、拍子、テンポ (1 拍の長さをマイクロ秒で)、小節線、リハーサルマークを運びます。IO_SMAF はどちらも中身をバイト列で持つだけです。

## 特別な値

| 値 | 意味 |
|---|---|
| `MMMD` (`4d 4d 4d 44`) | マジックナンバー。ffmpeg は、先頭が `MMMD` で 8 バイト目が `CNTI` のものを SMAF と判定する |
| `MMMD` の大きさ | ファイルの大きさ − 8。末尾の CRC 2 バイトを含む |
| 末尾 2 バイト | CRC-16 (多項式 0x1021、初期値 0xffff、最後に 0xffff と XOR)。ファイル先頭の `MMMD` から CRC の直前まで。ビッグエンディアン |
| チャンクの大きさ | ヘッダの 8 バイトを含まない。奇数でもパディングしない |
| ID の 4 文字目 | `MTR*`, `ATR*`, `GTR*` はトラック番号、`Dch*` は文字コード、`Awa*` は波形番号 |
| `00 00 00 00` | Handy Phone Standard の `Mtsq` の終わり (EOS) |
| `ff 2f 00` | Mobile Standard のシーケンスの終わり |
| `ff 00` | NOP |
| `f0 ... f7` | エクスクルーシブ |
| Copy Status の予約ビット | 1 で埋める |
| Copy Counts `ff` | 255 回以上 |
| Option の `\,` と `\\` | エスケープ |

`tests/data/handy.mmf` (181 バイト) の末尾 2 バイトは `01 01` で、先頭から 179 バイトを上の CRC-16 で計算した値 0x0101 と一致します。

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

- 大きさに CRC が入る: `MMMD` の大きさは CRC の 2 バイトを含みます。中のチャンクを「大きさの分」読むと、最後の 2 バイトが余ります。
- トラック番号入りの ID: `MTR`, `ATR`, `Dch` などは 4 文字目が文字ではありません。4 文字の ID で比べると見落とします。IO_SMAF は先頭 3 文字で見分けます。
- ffmpeg の出力: ffmpeg の mmf 出力 (`ffmpeg -i in.wav -f mmf out.mmf`) は、`OPDA` の中に `Dch` を置かず、直接 `VN:Lavf...,` のような文字列を入れます。IO_SMAF はこれを読めず、IO_Bit の例外で止まります。この「タグ:値,」の形は、vavi-sound の注記では `CNTI` の Option の書き方で、`OPDA` の中身の形ではありません。また ffmpeg の mmf 出力は末尾の CRC を書かず、`MMMD` の大きさも CRC の分を含みません (`libavformat/mmf.c`)。
- 文字コード: タグの値の文字コードは `Dch` の 4 文字目 (コードの種類) で決まります。日本の着メロでは Shift_JIS が多くあります。
- 機種ごとの違い: 音源 LSI ごとに鳴らせる音の数や音色が違います。

## 実装の違い

| 点 | go-smaf | vavi-sound | ffmpeg | IO_SMAF |
|---|---|---|---|---|
| CRC | 計算して比べる | | 書かない・見ない | 読まない。build で計算し直せる (`-c`) |
| `MMMD` の大きさ | 子を読んだ残りが 2 (CRC) でないとエラー | | CRC を含めずに書く | 見ない |
| `MTR*` | 3 つの形式を読む | 読む | 「MIDI like format」として断る | ヘッダと Handy Phone Standard の一部 |
| `ATR*` | (知らないチャンク) | 読む | ADPCM だけ読み書き | バイト列のまま |
| HPS の 2 バイトの Duration | (b0 & 0x7f) << 7 + 0x80 \| b1 | | | (b0 & 0x7f) × 256 + b1 |
| HPS のゲートタイム | 可変長 (1〜2 バイト) | | | 1 バイト |
| `Mtsu` | エクスクルーシブの列 | | | Duration の無いイベント列 |
| タグの文字コード | 0 のときだけ Shift_JIS | Shift_JIS (Windows-31J) | | バイト列のまま |

## 安全

SMAF を読むプログラムでは、次の点に気を付けます。

- 大きさを信用しない: チャンクやタグの大きさが、親のチャンクやファイルの残りより大きいことがあります。
- 入れ子の外を読まない: 中のチャンクやタグを読むときは、親のチャンクの大きさを超えないようにします。
- 終わりの無いシーケンス: `00 00 00 00` が無い `Mtsq` があります。チャンクの大きさで止めます。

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

`tests/data/handy.mmf` には、`OPDA` の `Dch` の中の奇数長のタグ、奇数長の `ATR` チャンク、知らない ID の奇数長のチャンクが入っています。チャンクの先頭を p、ペイロードの長さを n とすると、次のチャンクは `p + 8 + n` から始まります。SMAF にはパディングがありません。RIFF と同じつもりで偶数位置に切り上げると、次の ID の先頭 1 バイトを落とします。

外側の `MMMD` の大きさは、末尾の CRC の 2 バイトまで含みます。中のチャンクを読む範囲と CRC を分けておけば、最後の 2 バイトを次のチャンクのヘッダと読み違えずに済みます。

[テストデータ生成コード](https://github.com/yoya/IO_SMAF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_SMAF/blob/master/tests/run.php)

## うんちく

- SMAF は Synthetic music Mobile Application Format の略です。仕様概要は、スコア・オーディオ・グラフィック (テキスト表示を含む) のトラックを 1 つの形式にまとめて同期させ、著作権者名やコピーの可否も持てるので、着信メロディ、カラオケ、CM などのコンテンツに対応できる、としています。`CNTI` の Contents Type の区分はこれに対応します。
- 仕様概要は、SMAF のファイルは SMF のおよそ 1/2〜2/3 の大きさになる、としています。SMAF の音のイベントはゲートタイムを持ち、ノートオフを別に置きません (go-smaf の読み方)。
- MIME タイプは `application/vnd.smaf` (拡張子 `.mmf`) で、日本国内では `application/x-smaf` も併用されました。同じ一族に HV-Script (`application/vnd.yamaha.hv-script`、`.hvs`) と SMAF Phrase (`application/vnd.yamaha.smaf-phrase`、`.spf`) があります (仕様概要)。
- 仕様概要は、SMAF の仕様は YAMAHA の音源 LSI の種類によって微妙に違い、端末の運用も事業者ごとに違う、と断っています。同じ `.mmf` でも、どの機種で鳴るかはファイルだけでは決まりません。
- YAMAHA の SMAF サイト `smaf-yamaha.com` のドメインは、今は YAMAHA と関係の無いサイトに使われています。昔のページを見るときは Wayback Machine を使ってください。

## 仕様

- YAMAHA の SMAF の仕様書 (以前は YAMAHA のサイトで公開されていたが、今は読めない)
- YAMAHA「SMAF 仕様概要」(Wayback Machine): [目次](https://web.archive.org/web/2013/http://smaf-yamaha.com/jp/what/smaf_spec.html)、[Chunk 構造](https://web.archive.org/web/2013/http://smaf-yamaha.com/jp/what/s30.html)、[基本概念](https://web.archive.org/web/2013/http://smaf-yamaha.com/jp/what/s40.html)、[File Chunk](https://web.archive.org/web/2013/http://smaf-yamaha.com/jp/what/s51.html)、[Contents Info](https://web.archive.org/web/2013/http://smaf-yamaha.com/jp/what/s52.html)、[Optional Data](https://web.archive.org/web/2013/http://smaf-yamaha.com/jp/what/s53.html)、[Score Track](https://web.archive.org/web/2013/http://smaf-yamaha.com/jp/what/s54.html)、[PCM Audio Track](https://web.archive.org/web/2013/http://smaf-yamaha.com/jp/what/s55.html)、[Graphics Track](https://web.archive.org/web/2013/http://smaf-yamaha.com/jp/what/s56.html)、[Master Track](https://web.archive.org/web/2013/http://smaf-yamaha.com/jp/what/s57.html)、[MIME type](https://web.archive.org/web/2013/http://smaf-yamaha.com/jp/what/s60.html)
- [YAMAHA「About SMAF」](https://web.archive.org/web/2013/http://smaf-yamaha.com/what/about.html) (Wayback Machine。MA-1〜MA-7 の同時発音数)
- [vavi-sound](https://github.com/umjammer/vavi-sound) の `vavi.sound.smaf` (Java の実装。`ContentsInfoChunk` の注記、`tag.properties`、`language.properties`。確かめたのは 3087591 の版)
- [ffmpeg `libavformat/mmf.c`](https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/mmf.c) (ATR の読み書き)
- [go-smaf](https://github.com/but80/go-smaf) (Go による SMAF のパーサ。このページの多くはこれで確かめた。確かめたのは 545503d の版)
- [application/vnd.smaf](https://www.iana.org/assignments/media-types/application/vnd.smaf) (IANA のメディアタイプの登録)
- https://pwiki.awm.jp/~yoya/?SMAF
