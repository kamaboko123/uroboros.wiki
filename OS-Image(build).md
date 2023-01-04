# OSイメージ

## 各バイナリの説明

### IPL
`src/boot/ipl.s`  
MBRに書き込まれるバイナリです。  
OS全体のイメージのロードと、OSLへのジャンプを行います。  
ディスクの先頭のMBRにブートセクタとして書き込まれます。  

### OSL(boot.bin)
`/src/boot/boot.s`  
OS Loaderの略です。  
OS本体はC言語(32bit)のコードで記述するため、OS本体のコードを動作させる前に最低限必要なセットアップを行います。  
プロテクトモードへの移行や、ビデオモードの設定を行います。  

### OS本体(kernel.bin)
`src/kernel`
OS本体です。  
C言語で記述された複数のファイルで構成されます。  
エントリポイントは、`src/kernel/main.c`の`Main`関数です。


## イメージのビルド
OSイメージのビルドはMakefileにより自動化されていますが、ここでは手動でイメージを構築する際の基本的な手順と仕組みを説明します。

### IPLのビルド
IPLはNASMアセンブラで記述されています。  
```
# nasmによるアセンブル
# ELF形式のオブジェクトファイルに出力
nasm -f elf -o bin/ipl.bin.o boot/ipl.s

# IPL用のリンカスクリプトを使用してリンク
ld -m elf_i386 -T scripts/ipl.lds -o bin/ipl.bin bin/ipl.bin.o
```

リンカスクリプトは以下のような中身になっています。  
```
OUTPUT_FORMAT("binary");

SECTIONS {
    . = 0x7c00;
}
```

IPLはMBRに配置されるブートセクタになります。  
このブートセクタは自動的に0x7c00にロードされ、その先頭から実行が開始されます。  
そのため、開始アドレスを0x7c00とするようにリンカに指示します。  
また、IPLはこのあとmformatにより書き込みを行うため、出力はバイナリ形式(アセンブルにより生成された機械語のみ)を指定します。

### OSLのビルド
IPLのビルドと同様にnasmでアセンブル後にリンカでバイナリを出力させます。  

```
nasm -f elf -o bin/boot.bin.o boot/boot.s
ld -m elf_i386 -T scripts/boot.lds -o bin/boot.bin bin/boot.bin.o
```

OSL用のリンカスクリプトは以下のとおりです。  
```
OUTPUT_FORMAT("binary");

SECTIONS {
    . = 0xc000;
}
```
IPLによりこのOSLの読み込まれるメモリ上の位置が`0xc000`になるため、開始アドレスとして指定します。  
[Bootの説明](https://github.com/kamaboko123/uroboros/wiki/Boot#oslos-loader%E3%81%B8%E3%81%AE%E3%82%B8%E3%83%A3%E3%83%B3%E3%83%97)を参照。

### OS本体のビルド
WIP

#### フォントデータのビルド
WIP

#### 各種OSコードのビルド

##### Cコードのビルド
WIP

##### アセンブラコードのビルド
WIP

#### リンク
WIP

### イメージの作成
WIP