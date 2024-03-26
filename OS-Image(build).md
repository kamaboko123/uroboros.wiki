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
IPLによりOSLが展開されるアドレスが`0xc000`になるため、開始アドレスとして指定します。  
[Bootの説明](https://github.com/kamaboko123/uroboros/wiki/Boot#oslos-loader%E3%81%B8%E3%81%AE%E3%82%B8%E3%83%A3%E3%83%B3%E3%83%97)を参照。

### OS本体のビルド
OS本体はいくつかのCコード及びアセンブラコードで構成されます。  
OS本体のビルドは特段難しいことはなく、通常のソフトウェアと同じように、各コードからオブジェクトファイルを生成したあとにリンクを行っているだけです。

#### フォントデータのビルド
フォントデータはosaskのフォントデータを利用させてもらっています。  
ここでは詳細は割愛しますが、オブジェクトファイルを作成してOS本体とリンクできるようにします。  
フォントデータの場所: `src/font`
```
gcc -m32 -c bin/hankaku.s -o bin/hankaku.o
```

#### 各種OSコードのビルド

##### Cコードのビルド
各コードを32bit向けにビルドしてオブジェクトファイルを生成します。  
OSがないので当然nostdlibです。  
ここではこのドキュメント記述時点でのファイルを列挙しています。  

```
gcc -c -nostdlib -fno-builtin -fno-stack-protector -fno-common -fno-pic -m32 -O0 -Wall -std=c11 -I include -o bin/c/graphic.o kernel/graphic.c
gcc -c -nostdlib -fno-builtin -fno-stack-protector -fno-common -fno-pic -m32 -O0 -Wall -std=c11 -I include -o bin/c/stdlibc.o kernel/stdlibc.c
gcc -c -nostdlib -fno-builtin -fno-stack-protector -fno-common -fno-pic -m32 -O0 -Wall -std=c11 -I include -o bin/c/mem.o kernel/mem.c
gcc -c -nostdlib -fno-builtin -fno-stack-protector -fno-common -fno-pic -m32 -O0 -Wall -std=c11 -I include -o bin/c/main.o kernel/main.c
```

##### アセンブラコードのビルド
Cコードと同様にアセンブルしてオブジェクトファイルを生成します。
```
nasm -f elf -o bin/asm/asmlib.o kernel/asm/asmlib.s
```

#### リンク
Cとアセンブラコードから生成されたオブジェクトファイルをリンカに渡してリンクします。  
```
ld -m elf_i386 -e Main -Tscripts/kernel.lds -Map bin/kernel.map -o bin/kernel.bin bin/c/graphic.o bin/c/stdlibc.o bin/c/mem.o bin/c/main.o bin/asm/asmlib.o font/bin/hankaku.o
```

使用しているリンカスクリプトは以下のとおりです。
```
OUTPUT_FORMAT("binary");

SECTIONS {
    . = 0x00100000;
    .text : {
        bin/main.o(Main)
        *(.text)
    }
    
    .bss : {
        *(.bss)
    }
    
    .data : {
        *(.data)
    }
    
    .rodata : {
        *(.rodata)
    }
    
}
```
Cのコードが含まれているため、.text以外にも実行時に参照される各セクションが含まれています。  
ここでは開始アドレスを`0x00100000`としていますが、ブートローダによりこのアドレスに配置されるようになっています。  
また、uroborosではカーネルのアドレスは、ページング有効化前後で同じになるように設定されます。  
カーネルの配置場所は、物理アドレスで`0x00100000`から配置されますが、ページング有効化後にも同じアドレスでアクセスできるようにPDT/PDEが設定されます。  
[メモリマップ](https://github.com/kamaboko123/uroboros/wiki/Memory-map)を参照して下さい。

### イメージの作成
上記でコンパイル・生成された各データを結合していきます。  

### OSLとOS本体の結合
OSLとOS本体を結合させます。  
結合にはcatを使用しています。  
テキストファイルを連結させることにしか使ったことなかったのですが、バイナリであろうと何であろうと単純に2つのファイルを結合できるようです。
```
cat bin/boot.bin bin/kernel.bin > bin/kernel.sys
```
コマンドラインをみて分かる通り、OSL(boot.bin)のすぐ後ろにOS本体(kernel.bin)が存在することになります。  

#### OSLとkernelの配置の関係
詳しくは[Boot](https://github.com/kamaboko123/uroboros/wiki/Boot)で触れますが、OSLとカーネルの結合を行う理由を説明します。  
まず、OSL(`/src/boot/boot.s`)のコードを見てみると、最後に`kernel`というラベルで終了していることがわかると思います。  
```
kernel:
```
OSLはカーネルを再配置する際に、このラベルのアドレスをカーネル本体の先頭として、コピーを開始します。  
以下はOSLのまさにカーネル本体の再配置を行っているコードです。  
```
    mov esi, kernel
    mov edi, 0x00100000
    mov ecx, KERNEL_SIZE/4
    call memcpy

memcpy: ;esiのアドレスからediのアドレスにコピー 4byteずつecx回コピー
    mov eax, [esi]
    add esi, 4
    mov [edi], eax
    add edi, 4
    sub ecx, 1
    jnz memcpy ;引き算結果が0でなければmemcpyへ
    ret
```
kernelで示されるアドレスに格納されているデータを、0x00100000のアドレスにコピーしています。  
kernelで示されるアドレスに格納されているデータというのは、OSLの末尾、つまり結合されたカーネル本体のことです！  
  
本来はリンカでやらせるべきなのでしょうが、ここでは手動でリンクしているような感じですね。  
なぜこうなっているのかというと、はりぼてOSのブートがまさにこんな感じでそれを参考にしたからです。  
また、リンカでリンクしてしまうと、OSL自体も同じ.textセクションに配置されることになってしまい、カーネル本体だけを転送できなくなってしまうためです。  
(これはリンカスクリプトの書き方でなんとかなる気がする？)  
いずれにしてもあまりリンカには詳しくないのもあり、ひとまずこれで動くからヨシ！というところです。


### ディスクイメージの作成
ディスクイメージを作成にはmformatコマンドを使用します。  
mformatコマンドはDOSで使用する形式でディスクのフォーマットを行うコマンドです。  
```
mformat -f 1440 -B bin/ipl.bin -C -i bin/uroboros.img ::
```
`-f`オプションでファイルシステムのサイズを指定  
`-B`でMBRに書き込むバイナリを指定(IPLを書き込みます)  
`-C`はディスクイメージを作成するオプション  
`-i`と末尾の`::`の詳細は不明。[このあたり](https://hanachin.hateblo.jp/entry/2019/07/05/011453)が参考になるかも。

作成したイメージにOSL+OS本体のバイナリを書き込みます。  
```
mcopy bin/kernel.sys -i bin/uroboros.img ::
```

#### FATファイルシステムとOSのブート
これも詳しくは[Boot](https://github.com/kamaboko123/uroboros/wiki/Boot)で触れようと思いますが、DOSのディスクのファイルシステムはFAT形式にっています。  
FAT形式のファイルシステムbin/uroboros.imgを書き込んでいることになります。  
FATにおいて特定のファイルの配置場所(セクタ)を特定するには、文字通りFATを読み解く必要があります。  
しかし、現在のuroborosはOSの1ファイルのみであるため、素直に格納されていれば、FATのデータ領域の先頭にOSが格納されるはずです。  
uroborosのIPLでは、FATを読み解かず、アドレス決め打ちでこのアドレスにOS(OSL+OS本体)があるだろうという実装でブート処理を行っています。
```
    ;0x7e00(0x7c00 - 0x7dffはブートセクタがロードされている)を基準にして
    ;boot.binが置かれる位置は0x4200(FAT12の最初のデータ格納位置)である
    ;0x7e00 + 0x4200 = 0xc000
    jmp 0xc000
```
乱暴なやり方ですが、動くのでとりあえず良いのです（よくない）。  
もし、ちゃんと作ろうと思うと、IPLの時点ではまだC言語で書いたコードすら動かないので、リアルモード(16bit)を前提としたアセンブラで実装することになります。  
現時点ではブートローダが作りたいのではなく、OS本体を作りたいのでここでは本筋ではないため楽をすることにします。  
