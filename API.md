[[Home]] > [[機能|API]]

# 機能

`IO_SMAF` の公開メソッドの一覧です。結果の配列のキーは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## 読み込み・表示

| メソッド | 内容 |
|---|---|
| `parse($smafdata)` | SMAF のバイト列を読み、`headers` と `chunks` に入れる。読めないデータでは `IO_Bit_Exception` |
| `dump()` | `headers` と `chunks` を字下げして表示する |

## 内部で使うメソッド

どれも public ですが、`parse()` と `dump()` から呼ばれるものです。

| メソッド | 内容 |
|---|---|
| `parseDataChunks(&$reader)` | `IO_Bit` の現在の位置から、8 バイト以上残っている間チャンクを読み、配列で返す |
| `parseDataTags(&$reader)` | 4 バイト以上残っている間タグ (2 バイトの ID、2 バイトのサイズ、データ) を読み、配列で返す |
| `seekToAlphabet(&$reader)` | 英字のバイトの手前まで位置を進める |
| `nestedChunkIDSize($chunkID)` | 中身が入れ子になったチャンクの種類 (`Chunks` / `Tags`) を返す。入れ子でなければ 0 |
| `dumpChunks($chunks, $indent)` | チャンクの配列を表示する |
| `dumpTags($tags, $indent)` | タグの配列を表示する |
| `dumpTracks($tracks, $indent)` | イベントの配列を表示する |

## プロパティ

| プロパティ | 内容 |
|---|---|
| `headers` | ファイルチャンクの `ID` と `Size` |
| `chunks` | チャンクの配列 |
| `nestedChunkIDList` | 入れ子のチャンクの ID (先頭の文字) と種類の表 (`OPDA` → `Chunks`, `Dch` → `Tags`, `MTR` → `Chunks`) |
| `trackChunkIDList` | `MTR`, `ATR`, `GTR` (今は使われていない) |
