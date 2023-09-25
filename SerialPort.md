## はじめに
このページを読む前に、[割り込み](https://github.com/kamaboko123/uroboros/wiki/Interrupt)と[FIFO](https://github.com/kamaboko123/uroboros/wiki/FIFO(Queue))について理解しておくことをおすすめします。  
  
このページではPC/AT互換機においてシリアル通信を利用するまでの流れを説明します。  
8250/16450並びにその互換チップをターゲットにしています。  
ひとまず1byte単位での送受信ができるところまでを記載し、色々と細かいところは省きます。  
なお、内容的には以下のページからシリアルポートを使うための最低限の情報を日本語で記述しているだけになります。  

[Serial Ports - OSDev Wiki](https://wiki.osdev.org/Serial_Ports)  
[Serial Programming/8250 UART Programming - Wikibooks, open books for an open world](https://en.wikibooks.org/wiki/Serial_Programming/8250_UART_Programming)

また、モデムの設定やビット数・パリティの設定では、UARTの仕組みについて簡単に知っておき、言葉がわかっているとイメージが付きやすいかと思います。  
個人的には、UARTの説明は以下のページがわかりやすいと思いました。  
[UART――多様な非同期通信に対応可能なハードウェア通信プロトコル | アナログ・デバイセズ](https://www.analog.com/jp/analog-dialogue/articles/uart-a-hardware-communication-protocol.html)


## シリアル通信とは
シリアル通信とは、データを1本または2本の信号線を通じて送受信する通信方式です。  
シリアル通信の方式（プロトコル）には、RS-232CやUART、SPI、i2cなどがあります。  

送信・受信を1本で行う場合は送受信のタイミングを双方で決めておき、衝突しないようにする必要があります。  
送信・受信でそれぞれ1本の信号線を使う場合は、双方向で通信が可能です。  
大きなデータを送信するときには、そのデータをある単位(1byteとか)に分割して、並べて1つずつ送信します。  
一見一度に遅れるデータが少ないので効率が悪そうなですが、信号線が少ないので同期が簡単でクロックを上げやすいことでカバーできます。  
また、信号線が少ないことはハードウェアの配線コストを下げることにも繋がります。
（ただしシフトレジスタが必要になるなど送受信器の回路が若干複雑になる。パラレル通信の場合は、送受信器は単なるラッチで構成できる。）
  
OS自作において、シリアル通信を可能にすることは非常に重要です。  
なぜなら、シリアル通信を利用することで他の端末と情報のやりとりができるようになるからです。  
コマンドラインのようなユーザーインターフェースをシリアル通信により開発用のマシン（及びターミナルエミュレータ）と接続して、デバッグ情報を送受信できれば、開発の効率をあげることができます。  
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
|+0|データレジスタ。送信する場合にはデータを書き込み、受信する場合にはデータを読みとる。(DLAB有効時は、書き込まれたデータを除数の下位1byteとみなす)|
|+1|割り込み有効レジスタ(DLAB有効時は、書き込まれたデータを除数の上位1byteとみなす)|
|+2|FIFO制御レジスタ|
|+3|ライン制御レジスタ(最上位はDLAB)|
|+4|モデム制御レジスタ|
|+5|ラインステータスレジスタ|
|+6|モデムステータスレジスタ|
|+7|Scratch register（よくわかってない）|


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
（正確に言うと、ボーレートは1秒間の変調・復調回数です。UARTは1変調で1bitを送る通信規格なので、ボーレートとビットレートは等しくなります）  
一般的には9600, 384200, 115200などが使用されます。  
この値は通信するデバイス間で揃えておく必要があります。  
ボーレートの基準は115200であり、この数値を整数で割って、実際のボーレートを設定します。  
この割る値を設定するために、まずはDLAB(Divisor Latch Access Bit)と呼ばれるビットをラインコントロールレジスタに設定します。  
ライン制御レジスタには1byteの値をセットしますが、その1byteのうち最上位のbitがDLABです。  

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
それぞれ、書き込み先はCOMポートのデータレジスタのアドレスと、割り込み有効化レジスタのアドレスになります。  
DLABが有効になっているときには、データレジスタに書き込まれた値は除数の下位1byte、割り込み有効化レジスタに書き込まれた値は除数の上位1byteとみなされます。  
  
これでボーレートの設定が完了しました。  

#### ビット数とパリティの設定(ライン制御レジスタ)
ビット数とパリティはライン制御レジスタで設定します。  
ライン制御レジスタには1byteのデータを設定しますが、各ビットでビット数、ストップビット、パリティの設定を行います。  

ビット数は、1回の通信で何bitのデータを送受信するかという設定です。  
ストップビットは、データの後ろに付与されるデータの終わりを示すbitのことを示します。  
パリティは、送受信するデータにエラー検知用のbitを付与するかという設定です。  
これらの値も通信するデバイス間で揃えておく必要があります。  
ここでは8bit, stop bit 1、パリティなしで設定します。  

```
// bit0とbit1のパターンでビット数が決まる。8bitの場合は11
#define COM_LINE_BIT_8       3 << 0

// ストップビットの数(0の場合は1bit)
#define COM_LINE_STOP_BIT_1  0 << 2

// パリティの設定(0はなし)
#define COM_LINE_PARITY_NONE 0 << 3

io_out8(IO_PORT_COM1 + IO_PORT_COM_OFFSET_LINE_CTL, COM_LINE_BIT_8 | COM_LINE_STOP_BIT_1 | COM_LINE_PARITY_NONE);
```

また、上記の設定によりライン制御レジスタの最上位bitも0になり、DLABが無効になります。  


#### FIFOの設定(FIFO制御レジスタ)
一部の（というより比較的新しい）シリアル通信チップの中にはFIFOバッファが存在しており、そのFIFOバッファの動作を設定します。  
今回は簡単のためFIFO自体を無効にします。  
ビット0がFIFOの有効/無効を切り替えるフラグになっており、0の場合は無効になります。  

```
io_out8(IO_PORT_COM1 + IO_PORT_COM_OFFSET_FIFO_CTL, 0x00);
```

#### モデムの設定(モデム制御レジスタ)
モデム制御レジスタで設定する内容は、ハードウェアの動作の話になってしまい、筆者自身もあまり良くわかっていないところがあります。  
UARTの場合はとりあえず、0を大丈夫そうです。  
(いずれにしてもハードウェアが用意しないとエミュレータでの動作確認になってしまうので、あまり電気的な信号を意識する必要はないと思われます)
```
io_out8(IO_PORT_COM1 + IO_PORT_COM_OFFSET_MODEM_CTL, 0x00);
```

#### 割り込みの有効化(割り込み有効レジスタ)
最初に割り込み有効レジスタで無効のと同じ手順で、割り込みを有効化します。  
割り込みが発生させることのできる状態がいくつかあり、データを受信したときや、送信器が空のときなどがあります。  
ここでセットする1byteの各bitが、各割り込みの有効/無効を示します。  
ここでは、データ受信時の割り込みだけを有効にします。  

```
#define COM_IE_DA            1 << 0

io_out8(IO_PORT_COM1 + IO_PORT_COM_OFFSET_IE, COM_IE_DA); 
```

### データ受信(割り込みハンドラ)
データ受信時には割り込みが発生します。  
他の割り込みと同じように以下のようなハンドラを設定しておきます。   

```
;void int24_handler(void)
;serial COM1(IRQ4)
global int24_handler
int24_handler:
    push ds
    push es
    push fs
    push gs
    pusha
    call int_handler_serial
    popa
    pop gs
    pop fs
    pop es
    pop ds
    iret
```

`int_handler_serial`が割り込み処理の実態です。  
受信は対象のシリアルポートのデータレジスタ(シリアルポートのIOアドレス)を読み取るだけです。  
ここでは、そのあと受信データしたデータをキューに入れます。
実際にはこの受信データを使っていろいろな処理を行いますが、割り込みハンドラ内ではデータの受信だけに集中します。  
  
また、ラインステータスレジスタは、シリアルポート(チップ)の送受信データに関する状態がセットされています。  
このレジスタを読み取って、受信データが存在していることを確認してから、読み取り処理を行います。

```
#define COM_LINE_STATUS_READ_READY 1 << 0

bool serial_received(){
    // ラインステータスレジスタのbit0が立っていれば、データの読み取り準備ができている
    return io_in8(IO_PORT_COM1 + IO_PORT_COM_OFFSET_LINE_STATUS) & COM_LINE_STATUS_READ_READY;
}

uint8_t read_serial(){
    // データ受信の準備ができるまで待つ
    while(!serial_received());
    return io_in8(IO_PORT_COM1);
}

void int_handler_serial(){
    uint8_t data = read_serial();

    // シリアル用のキューにデータを入れる
    q8_in(SYSQ->com1_in, data);

    // PICに割り込み完了を通知
    io_out8(IO_PORT_PIC1_OCW2, PIC_OCW2_CMD_EOI);
}

```

### データ送信
データ送信は割り込みも不要なのでもっと簡単です。  
シリアルポートのデータレジスタに書き込めば送信されます。  
受信時と同じようにラインステータスレジスタを参照して、送信可能になるまで待つようにしています。  
また、念のため送信処理中は割り込みを無効にしています。  

```
#define COM_LINE_STATUS_TRANSMIT_EMPTY 1 << 5

bool serial_ready_transmit() {
    // ラインステータスレジスタのbit5が立っていれば、データの送信準備ができている
    return io_in8(IO_PORT_COM1 + IO_PORT_COM_OFFSET_LINE_STATUS) & COM_LINE_STATUS_TRANSMIT_EMPTY;
}

void serial_putc(char c){
    bool iflg = load_int_flag(); 
    io_cli();
    while(!serial_ready_transmit());
    io_out8(IO_PORT_COM1, c);
    store_int_flag(iflg);
}
```