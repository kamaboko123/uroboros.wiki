## GDTとは
GDT(Global Descriptor Table)とは、x86プロセッサにおいて、あるメモリ領域の扱い方やプログラムの実行方法を決めるための情報を記録しているテーブルです。  
GDTには8byte単位で、メモリ保護やタスクに関する情報が管理されます。  
GDTは通常CPUに1つだけ用意され、lgdt命令により読み込まれます。  
また、後述するSegment Descriptorはプロテクトモードへの遷移に必須で、GDTに含まれます。  
GDTを設定したあとCR0レジスタのPE bitをセットすることにより、プロテクトモードが有効になります。  

### Segment Descriptor
プロテクトモードでは「セグメント」と単位でメモリを切り分けて、メモリ空間を管理します。  
このセグメントにより「メモリ保護」が実現されます。  
もしメモリ保護がない場合、複数のアプリケーションが実行されているとき、あるアプリケーションが別のアプリケーションのデータ領域を参照できてしまいます。  
別のアプリケーションやOSのデータを破壊してしまったり、秘匿しておきたいデータに自由にアクセスできてしまうのは問題です。  
そこで出てくる考え方が「メモリ保護」で、あるアプリケーションのアクセス可能なメモリの領域を予め定義しておき、それ以外の空間にはアクセスしようとした場合にはエラーを起こすようにします。(一般的にはこのあと、このアプリケーションを強制終了させます)  
このメモリ保護はセグメント単位で行われ、各セグメントにはそのメモリの扱い方を設定します。  
(その領域に存在するデータをプログラムとして実行可能であるかどうか、データを読み書きできる権限レベルなど)
このセグメントを設定するためのデータ構造がSegment Descriptorです。  
  
#### Segment Descriptorの構造
```
63                                  48                                      32
+----------------------------------------------------------------------------+ 
|                |         |         |                   |                   |
|     base_h     |  Flags  | limit_h |    Access Byte    |     base_m        |
|        8       |   4     |   4     |        8          |         8         | 
+----------------------------------------------------------------------------+ 
31                                   16                                      0
+----------------------------------------------------------------------------+ 
|                                    |                                       |
|                base_l              |                limit_l                |
|                 16                 |                  16                   |
+----------------------------------------------------------------------------+ 
```

WIP

#### GDTRの構造
WIP
```
```

## TSS
WIP

## GDTのセットアップ
uroborosでは、セグメントによるメモリ管理はページングで実装し、セグメントは使用しません。  
しかし、プロテクトモードはセグメントが必須になるため、すべてのメモリ領域を指定したセグメントを作成します。  

### GDTエントリ作成
uroborosではプロテクトモードに遷移するまでの処理はアセンブラで実装されています。  
C言語に遷移するのはプロテクトモードに入ってからです。  
そのため、プロテクトモードに入るための最初のGDTの設定はアセンブラで記述する必要があります。  
この最初に設定するGDTはあくまでも最低限C言語によるプログラムを動かすだけの仮のものです。  
プロテクトモードに入った後、OSとして必要な正式なGDTをC言語で改めて設定します。  

## アセンブラ
詳しくは、[Boot](https://github.com/kamaboko123/uroboros/wiki/Boot)の項目も参照してください。  

メモリの全領域を指定するように、データ用・コード用のセグメントとしてそれぞれ設定します。  
バイナリをそのまま記述しているだけです。  
また、ldtr命令で指定するGDTRのデータも作成します。  
```
align 16
GDT0:
    DW 0x0000, 0x0000, 0x0000, 0x0000

    DW 0xffff, 0x0000, 0x9200, 0x00cf
    DW 0xffff, 0x0000, 0x9a00, 0x00cf
    DW 0xffff, 0x0000, 0xf200, 0x00cf
    DW 0xffff, 0x0000, 0xf800, 0x00cf

    ;GDT1(kernal データセグメント)
    ;DB 0xFF, 0xFF ; Segment Limit Low
    ;DW 0x0000 ; Segment Base Low
    ;DB 0x00 ; Segment Address Mid
    ;DB 10010010b ; Type(0-3)、S(4)、DPL(5-6)、P(7) カッコ内はビット
    ;DB 11001111b ; Segment Limit Hi(0-3)、AVL(4)、0(5)、D/B(6)、G(7)
    ;DB 0x00 ; Base Address Hi

    ;GDT2(kernel コードセグメント)
    ;DB 0xFF, 0xFF ; Segment Limit Low
    ;DW 0x0000 ; Segment Base Low
    ;DB 0x00 ; Segment Address Mid
    ;DB 10011010b ; Type(0-3)、S(4)、DPL(5-6)、P(7) カッコ内はビット
    ;DB 11001111b ; Segment Limit Hi(0-3)、AVL(4)、0(5)、D/B(6)、G(7)
    ;DB 0x00 ; Base Address Hi

    ;GDT3(user データセグメント)
    ;GDT4(user コードセグメント)

align 16
GDT:
    DW 8*5-1 ;GDTのサイズ - 1 [byte]
    DD GDT0
```
GDTの読み込みは簡単です。  
GDTRのアドレスを指定すればOKです。  
```
lgdt [GDT] 
```

## C言語
まずはGDTの構造体を作ります。  
```
typedef struct GDT{
    uint16_t limit_low;
    uint16_t base_low;
    uint8_t base_mid;
    uint16_t type: 4;
    uint16_t s: 1;
    uint16_t dpl: 2;
    uint16_t p: 1;
    uint16_t limit_high: 4;
    uint16_t avl: 1;
    uint16_t zero: 1;
    uint16_t db: 1;
    uint16_t g: 1;
    uint8_t base_high;
} __attribute__((__packed__))GDT;
```

GDTをセットアップする関数です。  
0番目のエントリはnull descriptorと呼ばれ、すべて0を入れます。  
1番目以降に、カーネル用・アプリケーション用のデータセグメントとコードセグメントをそれぞれ設定します。  
各セグメントの役割ごとに適切にフラグやアクセスバイトを設定します。  

```
#define GDT_SEGNUM_NULL 0            
#define GDT_SEGNUM_KERNEL_DATA 1     
#define GDT_SEGNUM_KERNEL_CODE 2     
#define GDT_SEGNUM_APP_DATA 3        
#define GDT_SEGNUM_APP_CODE 4        
#define GDT_COUNT 5                  

#define GDT_TYPE_DATA 0 << 3        
#define GDT_TYPE_CODE 1 << 3        
#define GDT_TYPE_CODE_CONFORM 1 << 2
#define GDT_TYPE_DATA_DOWN 1 << 2   
#define GDT_TYPE_CODE_RE 1 << 1     
#define GDT_TYPE_DATA_RW 1 << 1     

void init_gdt(GDT *gdt, GDTR *gdtr){
    //null descriptor
    gdt[GDT_SEGNUM_NULL].limit_low = 0;
    gdt[GDT_SEGNUM_NULL].limit_high = 0;
    gdt[GDT_SEGNUM_NULL].base_low = 0;
    gdt[GDT_SEGNUM_NULL].base_mid = 0;
    gdt[GDT_SEGNUM_NULL].base_high = 0;
    gdt[GDT_SEGNUM_NULL].type = 0;
    gdt[GDT_SEGNUM_NULL].s = 0;
    gdt[GDT_SEGNUM_NULL].dpl = 0;
    gdt[GDT_SEGNUM_NULL].p = 0;
    gdt[GDT_SEGNUM_NULL].avl = 0;
    gdt[GDT_SEGNUM_NULL].db = 0;
    gdt[GDT_SEGNUM_NULL].g = 0;

    //kernel data segment
    gdt[GDT_SEGNUM_KERNEL_DATA].limit_low = 0xffff;
    gdt[GDT_SEGNUM_KERNEL_DATA].limit_high = 0xf;
    gdt[GDT_SEGNUM_KERNEL_DATA].base_low = 0;
    gdt[GDT_SEGNUM_KERNEL_DATA].base_mid = 0;
    gdt[GDT_SEGNUM_KERNEL_DATA].base_high = 0;
    gdt[GDT_SEGNUM_KERNEL_DATA].type = GDT_TYPE_DATA | GDT_TYPE_DATA_RW; //(0010) ビットフィールド内はMSBを左として書けば良い
    gdt[GDT_SEGNUM_KERNEL_DATA].s = 1;
    gdt[GDT_SEGNUM_KERNEL_DATA].dpl = 0;
    gdt[GDT_SEGNUM_KERNEL_DATA].p = 1;
    gdt[GDT_SEGNUM_KERNEL_DATA].avl = 0;
    gdt[GDT_SEGNUM_KERNEL_DATA].db = 1;
    gdt[GDT_SEGNUM_KERNEL_DATA].g = 1;

    //kernel code segment
    gdt[GDT_SEGNUM_KERNEL_CODE].limit_low = 0xffff;
    gdt[GDT_SEGNUM_KERNEL_CODE].limit_high = 0xf;
    gdt[GDT_SEGNUM_KERNEL_CODE].base_low = 0;
    gdt[GDT_SEGNUM_KERNEL_CODE].base_mid = 0;
    gdt[GDT_SEGNUM_KERNEL_CODE].base_high = 0;
    gdt[GDT_SEGNUM_KERNEL_CODE].type = GDT_TYPE_CODE | GDT_TYPE_CODE_RE;
    gdt[GDT_SEGNUM_KERNEL_CODE].s = 1;
    gdt[GDT_SEGNUM_KERNEL_CODE].dpl = 0;
    gdt[GDT_SEGNUM_KERNEL_CODE].p = 1;
    gdt[GDT_SEGNUM_KERNEL_CODE].avl = 0;
    gdt[GDT_SEGNUM_KERNEL_CODE].db = 1;
    gdt[GDT_SEGNUM_KERNEL_CODE].g = 1;

    //application data
    gdt[GDT_SEGNUM_APP_DATA].limit_low = 0xffff;
    gdt[GDT_SEGNUM_APP_DATA].limit_high = 0xf;
    gdt[GDT_SEGNUM_APP_DATA].base_low = 0;
    gdt[GDT_SEGNUM_APP_DATA].base_mid = 0;
    gdt[GDT_SEGNUM_APP_DATA].base_high = 0;
    gdt[GDT_SEGNUM_APP_DATA].type = GDT_TYPE_DATA | GDT_TYPE_DATA_RW;
    gdt[GDT_SEGNUM_APP_DATA].s = 1;
    gdt[GDT_SEGNUM_APP_DATA].dpl = 3;
    gdt[GDT_SEGNUM_APP_DATA].p = 1;
    gdt[GDT_SEGNUM_APP_DATA].avl = 0;
    gdt[GDT_SEGNUM_APP_DATA].db = 1;
    gdt[GDT_SEGNUM_APP_DATA].g = 1;

    //application code segment
    gdt[GDT_SEGNUM_APP_CODE].limit_low = 0xffff;
    gdt[GDT_SEGNUM_APP_CODE].limit_high = 0xf;
    gdt[GDT_SEGNUM_APP_CODE].base_low = 0;
    gdt[GDT_SEGNUM_APP_CODE].base_mid = 0;
    gdt[GDT_SEGNUM_APP_CODE].base_high = 0;
    gdt[GDT_SEGNUM_APP_CODE].type = GDT_TYPE_CODE | GDT_TYPE_CODE_RE | GDT_TYPE_CODE_CONFORM;
    gdt[GDT_SEGNUM_APP_CODE].s = 1;
    gdt[GDT_SEGNUM_APP_CODE].dpl = 3;
    gdt[GDT_SEGNUM_APP_CODE].p = 1;
    gdt[GDT_SEGNUM_APP_CODE].avl = 0;
    gdt[GDT_SEGNUM_APP_CODE].db = 1;
    gdt[GDT_SEGNUM_APP_CODE].g = 1;

    //GDTR
    gdtr->size = GDT_COUNT * sizeof(GDT);
    gdtr->base = (uint32_t)gdt;

    //作ったGDTを読み込む
    lgdt((uint32_t)gdtr);
}
```


### lgdt命令



## めも
```
lgdt命令に指定するアドレスはリニアアドレスらしい。  
となると、最初にプロテクトモードに遷移するときに使ったGDTは、ページングが有効化後にも、lgdt命令でGDTRレジスタにセットしたアドレス(=仮想アドレスと解釈される)で参照できないといけない。  
一度読み込まれたGDTの内容は、シャドーレジスタ(CPU内部の見えないレジスタ)にキャッシュされ、GDTが再度読み込まれるのは、セグメントレジスタが変更されるとき。  
これは、割り込み(IDT)についても同じ。
→GDTを変更したら意図的にlong jump(セグメント間ジャンプ)して反映させよう
```