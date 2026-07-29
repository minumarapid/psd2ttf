# psd2ttf
Create pixel font from PSD file

## Overview

psd2ttf is a tool for creating fonts from PSD files. With psd2ttf, you can easily create fonts without having to use complex font software.

This repository provides both the core logic for converting .psd files to .ttf and an open-source CLI tool for using psd2ttf from the command line.

## Usage

The PSD file to be converted into a font must meet the requirements specified by psd2ttf.

psd2ttf splits each layer into the specified glyph size and assigns Unicode characters in order from the top left. At this time, the starting code must be specified in the layer name starting with `U+`(Unicode), `E:`(EUC-JP) or `J:`(JIS X 0208) (e.g., `U+5B57`, `E:BBFA`, `J:27/90`) as shown in the image. Layers with other names are ignored.

The CLI tool can be installed via cargo:

```bash
$ cargo install psd2ttf
```

You can specify the path to the .psd file from the command line to create a .ttf file.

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

## Credits

This project includes code derived from [ase2ttf](https://github.com/nuskey8/ase2ttf), created by nuskey8 and licensed under the Apache License 2.0.