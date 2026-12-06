[[Home]] > [[機能|API]]

# 機能

`IO_SMAF` の公開メソッドの一覧です。結果の配列のキーは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## 読み込み・表示

| メソッド | 内容 |
|---|---|
| `parse($smafdata)` | SMAF のバイト列を読み、`headers` と `chunks` に入れる。読めないデータでは `IO_Bit_Exception` |
| `dump($opts = array())` | `headers` と `chunks` を字下げして表示する。`$opts['hexdump']` が真なら、ファイルヘッダ、各チャンク (子を持つものはヘッダと固定のフィールドだけ)、各タグ、各イベントの後に、元の入力のバイト列の 16 進ダンプを出す |

## 書き出し

| メソッド | 内容 |
|---|---|
| `build($opts = array())` | `headers` と `chunks` からバイナリを作り、文字列で返す (表示はしない)。`$opts['crc']` が真なら末尾の CRC を計算し直す。詳しくは下 |

- 計算し直す: ファイルチャンク (MMMD)、各チャンク、各タグの大きさ (`Size` の値は使わない)
- 入力のバイト列から書き戻す (配列に入っていないもの): Mtsq / Mtsu のイベント (ノートの音程などのバイト、コントロールイベントのビット 5-4、2 バイトの Duration の書き方)、イベント列の後ろ (`00 00 00 00` や、知らないイベント以降)、長い Channel Status の 3 バイト目以降、チャンク列やタグ列の後ろの読まれなかったバイト、末尾の CRC
- イベントで書き換えられるのは `Duration`, `GetTime`, `Channel`, `Value` と、Program change と Bank Select の入れ替え。イベントのバイト列は配列の添字で入力と対応付けるので、要素を消すときは `unset()` で添字を詰めない
- `Exception` を投げる: 書いたものを parse し直すと配列と (大きさ以外) 合わない、値が範囲外、イベントを足した、ノートとコントロールイベントを入れ替えた、入力のチャンクの大きさと parse が読んだバイト数が違う (5 バイトより小さい CNTI など)、`crc` を指定したのに末尾が 2 バイトでない

## 内部で使うメソッド

どれも public ですが、`parse()`、`dump()`、`build()` から呼ばれるものです。

| メソッド | 内容 |
|---|---|
| `parseDataChunks(&$reader, $base = 0, &$layout = null)` | `IO_Bit` の現在の位置から、8 バイト以上残っている間チャンクを読み、配列で返す。`$base` は `$reader` のデータの入力での位置、`$layout` に配置が入る |
| `parseDataTags(&$reader, $base = 0, &$layout = null)` | 4 バイト以上残っている間タグ (2 バイトの ID、2 バイトのサイズ、データ) を読み、配列で返す |
| `restOf($reader)` | `$reader` の現在の位置から後ろのバイト列 (読み残し) を返す |
| `seekToAlphabet(&$reader)` | 英字のバイトの手前まで位置を進める |
| `nestedChunkIDSize($chunkID)` | 中身が入れ子になったチャンクの種類 (`Chunks` / `Tags`) を返す。入れ子でなければ 0 |
| `dumpChunks($chunks, $indent, $layout = null)` | チャンクの配列を表示する。`$layout` があれば 16 進ダンプも |
| `dumpTags($tags, $indent, $layout = null)` | タグの配列を表示する |
| `dumpTracks($tracks, $indent, $events = null)` | イベントの配列を表示する |
| `buildChunks`, `buildChunk`, `buildTags`, `buildEvents` | チャンク列、チャンク、タグ列、イベント列をバイト列にする |
| `buildValue($array, $key, $max, $where)` | build で値を取り出し、型と範囲を確かめる |
| `withoutSize($array)` | build の確かめで、`Size` を除いて比べられる形にする |

## プロパティ

| プロパティ | 内容 |
|---|---|
| `headers` | ファイルチャンクの `ID` と `Size` |
| `chunks` | チャンクの配列 |
| `nestedChunkIDList` | 入れ子のチャンクの ID (先頭の文字) と種類の表 (`OPDA` → `Chunks`, `Dch` → `Tags`, `MTR` → `Chunks`) |
| `trackChunkIDList` | `MTR`, `ATR`, `GTR` (build で、`TrackNumber` を 4 文字目に戻す ID) |
| `_bitio`, `_layout` | parse が覚える入力と、その配置 (位置、配列に入らないバイト)。`-h` と build の内部用 |
