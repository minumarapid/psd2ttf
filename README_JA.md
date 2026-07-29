# psd2ttf
 Create pixel font from PSD file

## 概要

psd2ttfはPSDファイルからフォントを作成するためのツールです。psd2ttfを用いることで複雑なフォントソフトを触ることなく、簡単にフォントを作成することができます。

このリポジトリは[ase2ttf](https://github.com/nuskey8/ase2ttf)を改変したものです。

## 使い方

フォント化するPSDファイルは、psd2ttfが指定する要件に沿ったものである必要があります。

psd2ttfは各レイヤーを指定されたグリフサイズで分割し、左上から順に文字コードを割り当てます。このとき、開始コードは`U+`(Unicode)・`E:`(EUC-JP)・`J:`(JIS X 0208)から始まるレイヤー名(例: `U+5B57`・`E:BBFA`・`J:27/90` いずれも`字`を指している )のいずれかで指定する必要があります。それ以外の名前のレイヤーは無視されます。


> [!TIP]
> `J:`(JIS X 0208) 指定は内部的にEUC-JPを使用しています。面終了後の自動繰り上げは行われません。

> [!NOTE]
> 使用クレートの仕様上、EUC-JPはJIS X 0212 / JIS X 0213に拡張されていません。

CLIツールはcargoからインストールすることが可能です。

```bash
$ cargo install psd2ttf
```

コマンドラインから.psdファイルのパスを指定して.ttfファイルを作成できます。

```text
$ psd2ttf -h
A Command-line tool for creating pixel fonts from PSD File

Usage: psd2ttf [OPTIONS] <PATH>

Arguments:
  <PATH>  

Options:
  -o, --output <OUTPUT>                            
      --copyright <COPYRIGHT>                      
      --family <FAMILY>                            
      --subfamily <SUBFAMILY>                      
      --font-version <FONT_VERSION>                
      --font-weight=<FONT_WEIGHT>                  
      --glyph-width=<GLYPH_WIDTH>                  [default: 16]
      --glyph-height=<GLYPH_HEIGHT>                [default: 16]
      --trim                                       
      --trim-pad=<TRIM_PAD>                        [default: 1]
      --line-gap=<LINE_GAP>                        [default: 0]
      --baseline=<BASELINE>                        [default: 2]
      --underline-position=<UNDERLINE_POSITION>    [default: 0]
      --underline-thickness=<UNDERLINE_THICKNESS>  [default: 1]
  -h, --help                                       Print help
  -V, --version                                    Print version
```

## 謝辞
このプロジェクトはApache License 2.0で公開されている[ase2ttf](https://github.com/nuskey8/ase2ttf)を改変したものです。
ase2ttfを作成されたnuskey8様に深く感謝いたします。