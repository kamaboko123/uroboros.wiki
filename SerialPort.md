## はじめに
このページを読む前に、[割り込み](https://github.com/kamaboko123/uroboros/wiki/Interrupt)と[FIFO](https://github.com/kamaboko123/uroboros/wiki/FIFO(Queue))について理解しておくことをおすすめします。  

## シリアル通信とは
シリアル通信とは、データを1本または2本の信号線を通じて送受信する通信方式です。  
送信・受信を1本で行う場合は送受信のタイミングを双方で決めておき、衝突しないようにする必要があります。  
送信・受信でそれぞれ1本の信号線を使う場合は、双方向で通信が可能です。  
シリアル通信の方式（プロトコル）には、RS-232CやUART、SPI、i2cなどがあります。  
OS自作において、シリアル通信を可能にすることは非常に重要です。  
なぜなら、シリアル通信を利用することで他の端末と情報のやりとりができるようになるからです。  
シェルのようなユーザーインターフェースをシリアル通信により接続したり、デバッグ情報を出力できるようになったりします。  
各プロトコルの電気的な話をしてしまうと、それぞれで1ページが必要になってくるので、ひとまず置いておいて、ここではPC/AT互換機でUART通信をとりあえず使えるようにするまでを記載します。  

## シリアルポートの使い方
### 初期化
PC/AT互換機にはいくつかのCOMポートが存在しており、以下のIOポートにマッピングされています。  
|IOポート|COMポート|
|:-|:-|
|0x03F8|COM1|
|0x02F8|COM2|
|0x03E8|COM3|
|0x02E8|COM4|

また、これらのIOポートからのオフセットにより、オフセットのベースとしたCOMポートの制御用のレジスタにアクセスできます。  

|IO port offset|レジスタ|
|:-|:-|
|+0|データレジスタ。送信する場合にはデータを書き込み、受信する場合にはデータを読みとる|
|+1|割り込み有効レジスタ|
|+2|FIFO制御レジスタ|
|+3|ライン制御レジスタ(最上位は後述するDLAB)|
|+4|モデム制御レジスタ|
|+5|ラインステータスレジスタ|
|+6|モデムステータスレジスタ|
|+7|Scratch register（よくわかってない）|


WIP  

これらのレジスタを適切に設定するのが最初にやるべきことです。  
以下のコードでは、上記のIOポートを以下のように定数として定義して設定していきます。  
```
#define IO_PORT_COM1 0x3f8

#define IO_PORT_COM_OFFSET_IE 1
#define IO_PORT_COM_OFFSET_FIFO_CTL 2
#define IO_PORT_COM_OFFSET_LINE_CTL 3
#define IO_PORT_COM_OFFSET_MODEM_CTL 4
#define IO_PORT_COM_OFFSET_LINE_STATUS 5

#define IO_PORT_COM_OFFSET_DLAB_LO 0
#define IO_PORT_COM_OFFSET_DLAB_HI 1
```

#### 割り込みの無効化
まずはシリアルポートからの割り込みを無効にしておきます。  
PICのIMRで割り込みを無効にしておけば大丈夫だと思いますが、念のためここでも無効にしておきます。

```
io_out8(IO_PORT_COM1 + IO_PORT_COM_OFFSET_IE, 0x00);
```


#### ボーレートの設定
ボーレートとは、1秒間にやりとりするデータ量(通信速度)です。  
一般的には9600, 384200, 115200などが使用されます。  
ボーレートの基準は115200であり、この数値を整数で割って、実際のボーレートを設定します。  
この割る値を設定するために、まずはDLAB(Divisor Latch Access Bit)と呼ばれるビットをラインコントロールレジスタに設定します。  
ラインコントロールレジスタには1byteの値をセットしますが、その1byteのうち最上位のbitがDLABです。  

```
#define COM_LINE_DLAB 0x80
io_out8(IO_PORT_COM1 + IO_PORT_COM_OFFSET_LINE_CTL, COM_LINE_DLAB);
```

DLABがセットされている場合、COMポートのアドレス及び、割り込み有効化レジスタにデータを送信すると、それらが基準のボーレートを割る整数となります。  
例えば384200にしたい場合は、3で割ることになるので、以下のように値を設定します。  

```
uint16_t baud_divisor = 0x0003;
io_out8(IO_PORT_COM1 + IO_PORT_COM_OFFSET_DLAB_LO, baud_divisor & 0xff);
io_out8(IO_PORT_COM1 + IO_PORT_COM_OFFSET_DLAB_HI, (baud_divisor & 0xff00) >> 8);
```

最初に記載した定数を参照すると分かりますが、IO_PORT_COM_OFFSET_DLAB_LOは0、IO_PORT_COM_OFFSET_DLAB_HIは1です。  
それぞれ、COMポートのアドレスと、割り込み有効化レジスタを指しています。  
そして、COMポートのアドレスには割りたい数の下位1byteを、割り込み有効化レジスタには上位1byteを設定します。  
  
これでボーレートの設定が完了しました。  

#### ビット数とパリティの設定
WIP