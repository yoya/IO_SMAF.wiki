# 紹介

IO_SMAF は、SMAF (Synthetic music Mobile Application Format、拡張子 .mmf) を解釈する PHP ライブラリです。
SMAF は YAMAHA の携帯電話向けの着メロ・音楽データの形式です。
チャンクの構造を配列に読み込み (parse)、ダンプし (dump) ます。作り直し (build) はありません。
バイト単位の読み込みに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.6 以降と IO_Bit (`^4.0`) が必要です。ctype 拡張 (`ctype_alpha()`) を使います。

yoya/io_smaf は Packagist に登録されていないので、Composer ではリポジトリを指定してから入れます。

```
% composer config repositories.io_smaf vcs https://github.com/yoya/IO_SMAF
% composer require yoya/io_smaf
```

`IO/SMAF.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` を読みます。サンプルは、composer で入れたプロジェクトのトップで動かします。

composer を使わない場合は、IO_SMAF と IO_Bit の `IO` を PHP の include_path に置きます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_SMAF.git
% cp -r IO_Bit/IO IO_SMAF/IO <PHP_INCLUDE_DIR>/.
```

## できること

- ファイルチャンク (MMMD) と、その中のチャンクの読み込み
- CNTI (コンテンツ情報) の値、OPDA の Dch チャンクのタグ (曲名 `ST` など) の読み込み
- スコアトラック (MTR) のヘッダと、Handy Phone Standard のシーケンスデータ (Mtsq) の一部のイベントの読み込み
- 構造のダンプ (`sample/smafdump.php`)

できないことは [[設計|Design]] の「既知の制限」にあります。

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_SMAF/wiki/Design) | クラス構成、データの持ち方 (配列のキー)、parse の流れ、既知の制限 |
| [利用方](https://github.com/yoya/IO_SMAF/wiki/Usage) | 読む・ダンプするコード例、サンプル |
| [機能](https://github.com/yoya/IO_SMAF/wiki/API) | 公開メソッドの一覧 |
| [SMAF 形式](https://github.com/yoya/IO_SMAF/wiki/Format) | SMAF の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_MFi](https://github.com/yoya/IO_MFi/wiki) | 同じく携帯電話の着信メロディに使われた形式 |
| [IO_MIDI](https://github.com/yoya/IO_MIDI/wiki) | 同じく演奏データを持つ、標準 MIDI ファイルの形式 |

ほかの音声の形式: [IO_SoundFont](https://github.com/yoya/IO_SoundFont/wiki), [IO_WAV](https://github.com/yoya/IO_WAV/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

依存の無い回帰テストです。テストのデータは合成したバイト列です。失敗すると終了コード 1 を返します。
