[[Home]] > [[利用方|Usage]]

# 利用方

配列のキーは [[設計|Design]]、メソッドの一覧は [[機能|API]] にあります。

例の `test.mmf` は、CNTI、OPDA (曲名 `ST` と作曲者 `SW` のタグ)、Handy Phone Standard のスコアトラック 1 つ (音色・バンクの指定と 2 つの音) の SMAF です。
composer で入れた場合は `require_once 'IO/SMAF.php';` の代わりに `require 'vendor/autoload.php';` と書きます。

## 読む

チャンクの一覧、タグ、イベントを表示する例です。`Duration` を足していくと、トラックの先頭からの時間になります。

```php
require_once 'IO/SMAF.php';

$smaf = new IO_SMAF();
$smaf->parse(file_get_contents('test.mmf'));

echo $smaf->headers['ID'].' '.$smaf->headers['Size'].PHP_EOL;
foreach ($smaf->chunks as $chunk) {
    echo $chunk['ID'].' ('.$chunk['Size'].')'.PHP_EOL;
    if ($chunk['ID'] === 'OPDA') {
        foreach ($chunk['Chunks'] as $dch) {           // Dch*
            foreach ($dch['Tags'] as $tag) {
                echo "  {$tag['ID']}: {$tag['Data']}".PHP_EOL;
            }
        }
    }
    if ($chunk['ID'] === 'MTR') {
        printf("  Format Type:%d Timebase D:0x%02x G:0x%02x\n",
               $chunk['Format Type'], $chunk['Timebase D'], $chunk['Timebase G']);
        foreach ($chunk['Chunks'] as $sub) {
            if ($sub['ID'] !== 'Mtsq') {
                continue;
            }
            $time = 0;
            foreach ($sub['Tracks'] as $ev) {
                $time += $ev['Duration'];
                $e = $ev['event'];
                if ($e['Type'] === 'Note Message') {
                    echo "    t=$time note gate={$e['GetTime']}".PHP_EOL;
                } else {
                    echo "    t=$time ch={$e['Channel']} {$e['Type']} {$e['Value']}".PHP_EOL;
                }
            }
        }
    }
}
```

```
MMMD 89
CNTI (5)
OPDA (26)
  ST: Test
  SW: Author
MTR (32)
  Format Type:0 Timebase D:0x02 G:0x02
    t=0 ch=0 Program change 5
    t=0 ch=0 Bank Select 2
    t=0 note gate=48
    t=48 note gate=48
```

## ダンプする

```php
require_once 'IO/SMAF.php';

$smaf = new IO_SMAF();
$smaf->parse(file_get_contents('test.mmf'));
$smaf->dump();
```

出力はサンプルの `smafdump.php` と同じです (下)。

## 書き換えて書き出す

曲名のタグと 2 つ目の音の `Duration` を書き換えて、CRC を計算し直して書き出す例です。`build()` は大きさを計算し直します。

```php
require_once 'IO/SMAF.php';

$smaf = new IO_SMAF();
$smaf->parse(file_get_contents('test.mmf'));
$smaf->chunks[1]['Chunks'][0]['Tags'][0]['Data'] = 'New Song';   // OPDA / Dch / ST
$smaf->chunks[2]['Chunks'][0]['Tracks'][3]['Duration'] = 96;     // MTR / Mtsq, the 2nd note
file_put_contents('out.mmf', $smaf->build(array('crc' => true)));

$out = new IO_SMAF();
$out->parse(file_get_contents('out.mmf'));
echo "MMMD:{$out->headers['Size']} OPDA:{$out->chunks[1]['Size']} Dch:{$out->chunks[1]['Chunks'][0]['Size']}\n";
$st = $out->chunks[1]['Chunks'][0]['Tags'][0];
echo "{$st['ID']} ({$st['Size']}): {$st['Data']}\n";
echo "Duration: {$out->chunks[2]['Chunks'][0]['Tracks'][3]['Duration']}\n";
```

```
MMMD:93 OPDA:30 Dch:22
ST (8): New Song
Duration: 96
```

音の音程は配列に入っていないので、入力のバイトのまま書かれます。書き戻せない変更 (イベントを足す、音を Program change に変えるなど) では `build()` が `Exception` を投げます。
`crc` を指定しなければ、CRC は読んだ値のまま書きます。

## 読めないファイル

途中で切れたデータなどでは、IO_Bit の `IO_Bit_Exception` (`Exception` の子) がそのまま投げられます。次は、OPDA に直接テキストが入った ffmpeg の mmf 出力を読んだ例です。

```php
require_once 'IO/SMAF.php';

$data = file_get_contents('ffmpeg.mmf');
$smaf = new IO_SMAF();
try {
    $smaf->parse($data);
} catch (Exception $e) {
    echo get_class($e).': '.$e->getMessage().PHP_EOL;
}
```

```
IO_Bit_Exception: getData: 16 < 8 + 1635149366
```

# サンプル

## smafdump.php

構造をダンプします。ファイルは引数か `-f <file>` で指定します (`-f -` で標準入力)。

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

`-h` を付けると、ファイルヘッダ、各チャンク (子を持つものはヘッダと固定のフィールドだけ)、各タグ、各イベントの後に、そのバイト列の 16 進ダンプが入ります (`dump(array('hexdump' => true))` と同じ)。

```
% php sample/smafdump.php -f test.mmf -h
(先頭略)
  ID:MTR
  TrackNumber:0
  Size:32
  Format Type:0
  Sequence Type:0
  Timebase D:2
  Timebase G:2
  Channnel Status:0
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000030                       4d  54 52 00 00 00 00 20 00         MTR      
0x00000040  00 02 02 00 00                                         
  Chunks:
    ID:Mtsq
    Size:18
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000040                 4d 74 73  71 00 00 00 12                Mtsq    
    Tracks:
      Duration:0 event:{Channel:0 Type:Program change Value:5} 
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000040                                          00 00 30                 0
0x00000050  05                                                 
      Duration:0 event:{Channel:0 Type:Bank Select Value:2} 
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000050     00 00 31 02                                       1 
(以下略)
```

## smafrebuild.php

parse して `build()` し直したものを標準出力に出します。`-c` で CRC を計算し直します。変更していないので、元のファイルと同じになります。読めないときはメッセージを STDERR に出し、終了コード 1 で終わります。

```
% php sample/smafrebuild.php -f test.mmf > out.mmf
% cmp test.mmf out.mmf
```
