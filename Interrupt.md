## 割り込み
割り込みとは、現在処理中のプログラムよりも優先度の高い要求が入った場合などに、現在の実行中のプログラムを一時中断し、予め指定された処理の実行に移る動作のことをいいます。  
割り込みは、CPUの資源の有効活用や、ユーザー操作に対する応答性の向上のために実装されます。  
割り込みの例でわかりやすいのは、マウスやキーボードといった周辺機器からの入力処理でしょう。  
  
これらの機器はユーザーが操作した場合に、データが生成されます。そしてそれはいつ起きるかがわかりません。  
もし割り込みがない場合、CPUは周辺機器に新しい入力がないかを定期的に確認する必要があります。(ポーリングと言います)  
これは周辺機器の数が多いと、すべての機器に新しいデータが存在しないかを確認する必要があるため、そのための処理時間も多くなります。  
また、一般的に周辺機器はCPUよりもかなり低速で動作するため、機器からのデータの読み出しを行う間CPUは待たされることになります。  
  
割り込みを使用すると、CPUは周辺機器から通知があった場合だけ、データを取りに行けば良いので、なにもないときは他の処理を実行できます。  
周辺機器は、入力があると割り込み信号をCPUに送り、CPUはその割り込み信号を受け取ると、現在の処理を中断し、予め設定された処理(割り込みハンドラ)の実行を始めます。  
この予め指定された処理の中で、周辺機器のデータを取得したり、その他必要な処理を行います。  
通常はこのあと中断していた処理を再開し、再び割り込みを待つことになります。  

このように、割り込みを使用すると、いつ発生するかわからない処理に対し、ポーリングを行う必要がなくなります。  
割り込みがあるまでCPUはほかのことができるので、CPUの処理能力を有効活用することができます。  
それに加えて、割り込み発生時には現在の処理を中断して、(例えばマウスやキーボード操作などの)割り込み処理を優先して行うので、応答性も向上します。  

## 割り込み時の動作の概要
割り込みには大きく分けて、ハードウェア割り込みとソフトウェア割り込みの2種類があります。  
ハードウェア割り込みとは、前述のように周辺機器からの入力の際に発生する割り込みです。（タイマやキーボード・マウスなど）  
ソフトウェア割り込みとは、プログラムの中で発生させることのできる割り込みで、INT命令を実行すると発生します。  
この2つは、細かな違いはありますが、いずれも発生すると、割り込みハンドラに処理が移るという点では同じです。  
  
また、割り込みには通常の割り込みと、例外(Exception)と呼ばれる割り込みが存在します。  
例外は、エラーのようなもので、実行しようとしている命令がなにかに違反していたり、矛盾しているときに発生します。  
  
割り込みを受け付けるにはまず、IDTと呼ばれるデータ構造を作ります。  
IDTには、IDTエントリと呼ばれるデータ構造が256個連なったもので、IDTエントリには割り込みハンドラのアドレスが記録されます。  
また、割り込みには、その割り込みのきっかけに応じて番号が与えられます。  
例えば、タイマ割り込みは0x20(これは可変です)、0除算例外は0x00(これは必ず0です)といった具合です。  
この割り込み番号1つが、IDTエントリ1つと対応しており、割り込み番号ごとに個別の割り込みハンドラを結びつけます。  
CPUは割り込みが発生すると、IDTの中から割り込み番号に応じて一つのIDTエントリを参照し、そのIDTエントリに記録された割り込みハンドラを実行します。  
  
割り込み時にCPUは自動的に、特権レベルを引き上げたり、割り込み前のレジスタの値をいくつかスタックにpushしたりします。  
割り込みハンドラ内では、必要に応じて他に保存するべきレジスタをpushしたり、CPUにより自動的にpushされたこれらのレジスタの値を利用することもできます。  
割り込み処理が完了したら、スタックを割り込み直後の状態まで戻したあと、`iret`命令を呼ぶことにより、割り込み前の処理に戻ることができます。  
(CPUが自動的にいくつかのレジスタの値をスタックにpushして保存しておくのは、このときに割り込み発生前の処理に戻るためです)

### 例外
例外の種類とか  
WIP

## PIC

### PICとは
PC/AT互換機にはIntel 8259というPIC(Programable Interrupt Controller)チップが搭載されています。  
現代のCPUでは、もはやこのチップは単体で存在せず、サウスブリッジなどに互換回路として残っているようです。  
(なお現在はIOAPICというより高性能・高機能なPICが搭載されており、近代的なOSはこちらを使用します。UroborOSでは8259を使用します)  
8259チップ自体はなくなったとはいえ、ソフトウェアからの制御方法は依然として変わりません。(一部使えないモードなどもあると思いますが)  
なので、ここでは8259チップが存在するものとして、動作や制御方法、使い方を説明します。  

PICは複数の周辺機器の割り込み信号をまとめて管理するためのチップです。  
周辺機器はCPUに割り込みを要求する際に、割り込み信号を送ります。  
周辺機器が多くなるとそれだけCPUも割り込み信号用のピンを増やす必要が出てきます。  
加えて、複数の割り込みが発生する場合には、その優先度も考慮して割り込みを処理する必要があります。  
これらを解決するのがPICです。PICには複数の周辺機器の割り込み信号が接続され、それら機器からの割り込み信号の有効/無効や優先度を管理します。  
CPUはPICと接続されており、周辺機器の割り込み要求はPIC経由でCPUに通知されます。  
CPUはPICによる割り込み要求があると、ハードウェア割り込みとして割り込み処理を開始します。  

### 8259 PICの構造と動作の概要
#### 8259の構造
8259Aのデータシートより
![8259_block_diagram](https://github.com/kamaboko123/uroboros/wiki/img/8259_block_diagram.png)

#### 8259のカスケード接続
x86では8259はCASピンを通してカスケード接続されています。  
また、slaveからの割り込み要求(INTピン)はmasterのIR2に接続され、masterを通じてCPUに割り込み要求が発行されます。  
8259 1つだと8個しか割り込みを扱えませんが、カスケード接続することにより15個の割り込みを扱うことができます。  
なお、8259は最大8個のチップをカスケードし最大64個の割り込みを扱うことができるようです。  
```
                 [CPU]
                   |             +---------------------+
                   |             |                     |
            +-----------------+  |               +-----------------+
            |   Master PIC    |  |               |   Slave PIC     |
            |                 |  |               |                 |
    IRQ0----| Timer           |  |   IRQ0(8) ----| Real-Time Clock |
    IRQ1----| Keyboard        |  |   IRQ1(9) ----| [Reserved]      |
+---IRQ2----| [Slave PIC]     |  |   IRQ2(10)----| [Reserved]      |
|   IRQ3----| Serial Port 2   |  |   IRQ3(11)----| Mouse           |
|   IRQ4----| Serial Port 1   |  |   IRQ4(12)----| Co-Processor    |
|   IRQ5----| Parallel Port 2 |  |   IRQ5(13)----| Audio Device    |
|   IRQ6----| Floppy Drive    |  |   IRQ6(14)----| Network Card    |
|   IRQ7----| Parallel Port 1 |  |   IRQ7(15)----| USB Controller  |
|           +-----------------+  |               +-----------------+
|                                |
+--------------------------------+
```
  
masterの割り込みはIRQ0-7, slaveの割り込みはIRQ8-15として各IRピンに対する割り込み要求に対して番号が振られています。  
割り込み要求は、後ろに割り込み番号をつけてIRQn(InteRrupt reQuest)と表現されます。  
masterとslaceでチップは別れていますが、カスケード接続により割り込み番号ベクタは連番になってくれます。  
(ただし、slaveとの接続に使っているIR2はこれ自体がIRQとして要求されることはなく、slave側のIRQ番号で要求されます)  

#### 割り込み時の動作の概要
IRピンがアサートされると、IRR(Interrupt Request Register)の対応するbitを立て、CPUに対して割り込み要求を発生させます。  
割り込み要求を受け取ったCPUは、割り込みを受け付けた旨をINTAピンを通じてPICに伝えます(ACK)。  
CPUは最初のACKでは、ACKを送信するだけで特に何も行いません。  
8259はACKを受け取ると、IRRに立っているビットのうちどれを優先するか(通常はIR番号が最も若いもの)を決定します。  
そして、最も優先度の高いIRに対応するISR(In Service Register)のビットを立てます。  
ISRがセットされると、これより優先度の低い割り込みは自動的にマスクされます。  
(優先度の高い割り込みが入ると、割り込み処理中であってもISRが更新されるようです)  
そして、CPUから2回目のACKが送信されると、8259はデータバスにISRで割り込み対象としたIRQの番号を出力します。  
CPUはIRQ番号に応じて、予め設定された割り込みハンドラに処理を移し、割り込み処理を開始します。  
割り込み処理が完了すると、CPUは8259に対してEOI(End Of Interrupt)コマンドを送信し、割り込み処理が完了したことを通知します。  
EOIを受け取った8259は、ISRのビットをクリアします。  
もし優先度の高い割り込みがISRに残っている場合は、再び割り込みを受けた旨をCPUに通知し、割り込み要求を発生させます。  
ISRがクリアされていて、もしこの時点でIRRに割り込み要求がある場合は、再び優先度を決定し割り込み要求を発生させます。  
(IRRは割り込み処理中でも割り込み要求があれば、ビットが立ち、割り込み処理待ちとして扱われます)  
IMRもクリアされていると、最初の状態に戻り、次の割り込み要求を待ちます。  

### 8259 PICの初期化
8259の初期化のためにいくつかのデータを8259に送信する必要があります。  
この初期化のためのデータをICW(Initial Control Word)と呼びます。  
ICWは、8bitのデータで、形式によってICW1からICW4までが存在します。  
これらICW1からICW4までのデータを送信することで、8259の初期化と設定を行うことができます。  
  
x86システムには8259は2つ存在し、この2つはカスケード接続されていて、それぞれmaster, slaveとして動作します。  
また、CPUにはそれぞれのPICとデータをやり取りするためのIOポートが割り当てられています。  
実際には、以下に示すようなポートが8259に存在しているわけではなく、8259にはいくつかの制御用のピンとデータ用のピンが存在するだけです。  
これらのピンがデータバスとアドレスバス、コントロールバスに繋がっており、CPUはそれらのバスを通じて8259を制御しているようです。  
(なお現代のCPUでは、CPU内部に組み込まれており単一のチップではなく、このあたりのバスの作りも変わっていると思います)  
それぞれのポートの使い方については、後述します。  
|IOポート|用途|
|:-|:-|
|0x20|(PIC1) コマンドポート|
|0x21|(PIC1) データポート|
|0xA0|(PIC2) コマンドポート|
|0xA1|(PIC2) データポート|


##### ICW1
このコマンドを発行すると初期化が開始します。8259の内部的ではいくつかのレジスタがクリアされたり、初期値になります。  
**ICW1はコマンドポート(PIC1の場合はIOポート0x20)に書き込みます。**  
**ICW2-4は、このICW1に続けてデータポート(PIC1の場合はIOポート0x21)に書き込む必要があります。**  
  
各bitの役割は以下の通りですが、x86の場合 `0x11` = `0001 0001` を設定すればOKです。  
  
bit0: ICW4を使用する場合にセットする  
bit1: PICを単体で使う場合にセットする。x86では通常カスケード接続して使うので0でOK。  
bit2: 0固定。x86では使わない。  
bit3: 割り込みのトリガモード。0の場合はエッジトリガモード(立ち上がりエッジで割り込みが発生する)、1の場合はレベルトリガモード(入力がHであれば割り込みが発生する)  
bit4: 1固定
bit5-7: MCS-80/85モードのときのみ使う。x86では0にしておく。
  
###### 補足
bit2とbit5-7はMCS-80/85モードにおいて、割り込みハンドラのベクタ番号(≒アドレス)を指定するのに使用するようです。  
8086モードとして使う場合には意味をなさない値ですが、調べたのでメモとして残しておきます。  
MCS-80/85モードでは割り込みベクタ番号は8bitで通知されます。  
bit2はcall address intervalと呼ばれ、ベクタ番号の間隔が決まります。  
bit5-7は、bit2が1の場合は上位3bit、bit2が0の場合は上位2bitになります。  

bit2=1のとき(下位2bit空け=このままアドレスとして使用すれば4byte単位)  
```
IR0: ***00000
IR1: ***00100
IR2: ***01000
IR3: ***01100
IR4: ***10000
...
```
bit2=0のとき(下位3bit空け=このままアドレスとして使用すれば8byte単位)  
```
IR0: **000000
IR1: **001000
IR2: **010000
IR3: **011000
IR4: **100000
...
```

##### ICW2
ICW2では、割り込み番号の上位5bitを設定します。これをベースとして、下位3bitについてはPICの割り込み番号がそのまま使用されます。  
x86では割り込み番号は8bit(0-255)であり、このうち0x00-0x1FはCPUが使う割り込み番号として予約されています。  
そのため、0x20以降を使用するように設定します。  
例えば、ここで`0x20(=0010 0000)`を設定すると、bit3-7を取って上位5bitとし、割り込み番号3bitを付加して`00100000(=0x20)`がベースになります。  
IR5に割り込みが入った場合、8259が出力する割り込み要求番号は`00100000(0x20) + 0101(0x05) = 0010101(0x25)`になります。  

**また、ICW2は、コマンドポートへのICW1の書き込みに続けて、データポート(PIC1の場合はIOポート番号0x21)に書き込みます。**    
  
各bitの役割  
bit0-2: x86では無視される  
bit3-7: 割り込み番号の上位5bit  

##### ICW3
ICW3は、masterとslaveのPICがどのように接続されているかを設定するコマンドです。  
master向け・slave向けそれぞれに異なる形式になっています。  
**これもICW2に続けてデータポートに書き込みます。**  
  
master(PIC1)向けの形式  
bit0-7: slaveが接続されているmaster側のIRQに当たるbitをセットします  
x86では通常IRQ2にslaveが繋がっているので、bit2をセットします。  
よって、書き込む値は`0x04(=00000100)`です。  
  
slve(PIC2)向けの形式  
bit0-2: slaveが接続されているmster側のIRQの番号を2進数でセットします  
bit3-7: 0固定  
前述の通り、x86では通常IRQ2にslaveが繋がっているので、書き込む値は`0x02(=00000010)`です。  

##### ICW4
ICW4はPICの動作を設定するコマンドです。  
x86で動かすためにbit0だけセットしておけばOKです。`0x01`を設定しておけばOKです。  
**これもICW3に続けてデータポートに書き込みます。**  
  
bit0: 動作モードの設定。8086モードの場合は1に設定します。MCS-80/85モードの場合は0です  
bit1: EOIのモードの設定。1を指定すると自動モードになり、CPUの割り込みの受付時(8259的にはINTAがピンアサートされる)に自動的に割り込み終了とみなす。  
      0の場合は明示的にEOIコマンドを受け取るまでは割り込み終了とならない。(Uroborosではこっちのモードを使う)  
bit2: bit3がセットされている場合、バッファの設定に使われるが、使わないので省略。  
bit3: セットすると8259がバッファモードで動作します。  
bit4: セットするとSpecial Fully Nested Modeで動作します。8259 PICを複数カスケード接続する場合に使うようです。(よくわかってない)  
bit5-7: 0固定  

##### OCW1(IMRの設定)
IMR(Interrupt Mask Register)は、8259 PICに存在する割り込みの有効/無効を切り替えるためのマスクが格納されるレジスタです。  
IMRはOCW(Operation Command Word)と呼ばれるコマンドのうち、OCW1という形式で設定します。  
**IMRは8259 PICの動作中にいつでも変更可能であり、データポートに書き込みます。**  
  
bit0-7: それぞれIRQ 0-7(slaveの場合はIRQ 8-15)のうち割り込みをマスクしたい(無効にしたい)bitをセットします。

#### 初期化のサンプルコード
以上のICWの役割を踏まえて初期化のコードを書いてみます。  
- 引数
    - imr
        - PICのIMRにセットする値を指定します。16bitで上位8bitがslave用, 下位8bitをmaster用にしています。
        - 例えばIRQ 0(PIT タイマーIC)の割り込みだけを有効にしたければ、`0xfffe`を指定します。  
    - intr_vec_base
        - PICからの割り込み要求の最初の番号を指定します。(0x20以上)  

```
#define IO_PORT_PIC1_COMMAND 0x20
#define IO_PORT_PIC1_DATA 0x21
#define IO_PORT_PIC2_COMMAND 0xA0
#define IO_PORT_PIC2_DATA 0xA1
#define IO_PORT_PIC1_OCW2 0x20

#define PIC_ICW1_BASE 0x10
#define PIC_ICW1_ICW4 0x01

#define PIC_ICW4_8086 0x01

// Master PICのどこにSlave PICがつながっているか
// Master側とSlave側でフォーマットが異なる
// Master側 00000100 (IR2につながっているので2bit目を立てる)
#define PIC_ICW3_MASTER 0x04
// Slave側 00000010 (Master側の番号をそのまま2進表記)
#define PIC_ICW3_SLAVE  0x02

void init_pic(uint16_t imr, uint32_t intr_vec_base){
    // imr: PICに設定するマスク(master=>下位8bit, slave=>上位8bit)
    // intr_vec_base: 割り込みベクタ番号のベース

    // ICW1(初期化開始、ICW4あり)
    io_out8(IO_PORT_PIC1_COMMAND, PIC_ICW1_BASE | PIC_ICW1_ICW4);
    io_out8(IO_PORT_PIC2_COMMAND, PIC_ICW1_BASE | PIC_ICW1_ICW4);

    io_wait();

    // ICW2(割り込み番号のベースを設定)
    io_out8(IO_PORT_PIC1_DATA, intr_vec_base);
    io_out8(IO_PORT_PIC2_DATA, intr_vec_base + 8);

    io_wait();

    // ICW3(MasterのどのIRにSlaveがつながっているか設定)
    io_out8(IO_PORT_PIC1_DATA, PIC_ICW3_MASTER);
    io_out8(IO_PORT_PIC2_DATA, PIC_ICW3_SLAVE);

    io_wait();

    // ICW4(8086モードに設定)
    io_out8(IO_PORT_PIC1_DATA, PIC_ICW4_8086);
    io_out8(IO_PORT_PIC2_DATA, PIC_ICW4_8086);

    io_wait();

    //IMR設定(Master側は下位8bit)
    io_out8(IO_PORT_PIC1_DATA, imr & 0x00FF);
    //IMR設定(Slave側は上位8bit)
    io_out8(IO_PORT_PIC2_DATA, (imr & 0xFF00) >> 8);

    io_wait();
}

```

### 割り込み処理完了後の通知
前述の通り、8259には操作のためのOCWと呼ばれるコマンドワードがあります。  
割り込み完了後には、OCW2で割り込み処理が完了したことを8259に通知します。  

#### OCW2(EOI)
8259はISRと呼ばれる内部のレジスタで、現在有効な割り込み要求を管理しています。  
ISRのbitが立っている場合、8259はCPUが割り込み処理を完了していないとみなし、現在処理中の割り込みより優先度の低い割り込み要求を発生させません。  
割り込み処理が完了した場合、次の割り込みを受け付けるためにこのISRをクリアする必要があります。  
このときに使用されるコマンドがEOI(End Of Interrupt)です。  
  
EOIにはいくつか種類がありますが、Uroborosで使うのは指定EOIと呼ばれるものです。  
指定EOIでは、IRQを指定してそれに対応するISRのビットをクリアします。  
これにより、指定されたIRQからの割り込み処理が終了したことをPICに通知し、新たな割り込みを受け付けられるようにします。  

##### 補足: 非指定EOI  
非指定EOIというEOIも存在し、こちらは現在立っているISRのbitのうち最も優先度の高いbitをクリアします。  
しかしこれの使用は少し注意が必要だと思われます。(以下の理解があっているかわかりませんが...)  
  
フルネストモード(デフォルト)で8259を動作させている場合、ISRのビットは複数立つ可能性があります。  
ある割り込み処理中に、より優先度の高い割り込みが発生した場合です。  
このときOSがネストされた割り込みをサポートしない（割り込み処理中はCPUの割り込み許可フラグを無効にしている）場合、この優先度の高い割り込みを処理しないことになります。  
ここで、割り込み処理完了後にPICに対して非選択EOIを発行すると、まだ処理していない優先度の高いISRのビットをクリアすることになってしまい、割り込みが正しく処理されません。  
よって、OSがネストされた割り込みをサポートしない場合は非指定EOIの使用を避ける必要があるのではないかと考えられます。  

#### サンプルコード
引数にIRQ番号(0-15)を渡すことで、指定されたIRQに対する指定EOIを送信します。  
**もし対象のIRQがslaveに存在する場合はslaveにもEOIを送る必要があります。**  
また、slave側を先にクリアしておく必要があるようです。  
おそらくレベルトリガモードで動作させている場合、先にmasterをクリアしてしまうと、slave側の割り込み要求が残ってしまい再びトリガしてしまうためだと思います。(この理解が合っていればエッジトリガモードなら関係ないかも)  

```
//コマンドポートに送信する
#define IO_PORT_PIC1_OCW2 0x20
#define PIC_OCW2_CMD_EOI_BASE 0x60

void pic_eoi(uint8_t irq){
    if(irq >= 8){
        // slave側、master側それぞれにEOIを送る(slaveはIRQ2に繋がっている)
        // どちらにも同じIRQ番号を送っているケースも見られたので、CPUかチップセットでうまいことやってくれるのかもしれない
        io_out8(IO_PORT_PIC2_COMMAND, PIC_OCW2_CMD_EOI_BASE % 7);
        io_out8(IO_PORT_PIC1_COMMAND, PIC_OCW2_CMD_EOI_BASE + PIC_IMR_IRQ2);
    }
    else{
        io_out8(IO_PORT_PIC1_COMMAND, PIC_OCW2_CMD_EOI_BASE | irq);
    }
}
```

### 8259 PICの参考文献
[8259データシート](https://pdos.csail.mit.edu/6.828/2004/readings/hardware/8259A.pdf)  
[8259 Programmable Interrupt Controller](https://www.thesatya.com/8259.html#ocw1)  
[０から作るOS開発　割り込みその２　PICとIRQ](http://softwaretechnique.web.fc2.com/OS_Development/kernel_development03.html)  
[パソコンのレガシィI/O活用大全](https://www.cqpub.co.jp/column/books/2001a/34331pc_legacy/default.htm)  
[Interrupts](https://ece-research.unm.edu/jimp/310/slides/8086_interrupts.html)  
  ([University of Maryland, Baltimore County (UMBC)のSystems Design and Programming 講義資料](https://ece-research.unm.edu/jimp/310/))

## IDT
IDTには割り込み時のハンドラを管理しているテーブルです。   
IDTにはGate Descriptorと呼ばれる形式で、割り込み発生時のハンドラなどが記述されたエントリが256個並べられます。  
割り込みが発生した際には、割り込み番号に応じてこのIDTに記述されているエントリが参照されます。  
割り込みベクタ0x20なら、ここに並んだエントリの中から0x20(=32)番目のエントリが参照されます。  
そして、各エントリに記載されたハンドラのアドレスなどの情報をもとに、指定された割り込みハンドラにジャンプします。

### Gate Descriptorの構造
以下にGate Descriptor(IDTのエントリ)の構造を記述します。  

```
63                                   48                                      32
+----------------------------------------------------------------------------+ 
|                                    |   |     |   |           |             |
|             offset_hi              | P | DPL | 0 | gate_type |  Reserved   |
|                16                  | 1 |  2  | 1 |     4     |      8      |
+----------------------------------------------------------------------------+ 
31                                   16                                      0
+----------------------------------------------------------------------------+ 
|                                    |                                       |
|              selector              |               offset_lo               |
|                 16                 |                  16                   |
+----------------------------------------------------------------------------+ 
```
**offset_hi, offset_lo**: 割り込み時に呼び出すハンドラのアドレス。(上位,下位各16bitで合計32bit)  
**selector**: 割り込みハンドラを実行するのに適切な[GDT](https://github.com/kamaboko123/uroboros/wiki/GDT)内のコードセグメントを指定します  
**P**: 1をセットするとこのGate Descripterが有効になります  
**DPL**: このGate Descripterを呼び出すことができる特権レベルを指定します(ただしハードウェア割り込みの場合は無視される)  
**gate_type**: このGate Descripterの種別を指定します。主なタイプは以下の通り  
  &emsp;**0x5**: タスクゲート(selectorで、GDT内のTSSを指定することでそのタスクへスイッチする)  
  &emsp;**0xE**: 32bit 割り込みゲート(offsetで指定されたハンドラへジャンプする)  
  &emsp;**0xF**: 32bit トラップゲート(offsetで指定されたハンドラへジャンプする、割り込みと違いIFフラグはクリアされる)  

### ITDR
IDTRはIDTの先頭アドレスと、IDTのサイズを記録しているレジスタです。  
以下のような構造になっています。  
```
47                                     15     0
+--------------------------------------+------+
|              idt base                | size |
+--------------------------------------+------+
```
この形式でどこかのメモリ上にデータを配置し、`lidt`命令でアドレスを指定することで、上記で指定されるIDTが設定されます。  


### IDTとIDTR設定のサンプルコード
`set_idt`は上述のIDTエントリの構造体をもとにIDTエントリを設定しているだけです。  
指定した割り込みベクタにハンドラが設定されます。  
`GDT_SEGNUM_KERNEL_CODE`はカーネルのコードセグメントです。  
詳細は[GDT](https://github.com/kamaboko123/uroboros/wiki/GDT)の項目を参照してください。  
(ひとまず現状ではすべての割り込みはカーネルのコードとして動作します。)  
  
`init_idt`では`set_idt`関数を使用して、各割り込みベクタにハンドラを設定し、IDTRにIDTのアドレス・サイズを設定しCPUにIDTを設定しています。  
`int_handler_null`は、特に指定がない場合においてとりあえず設定しておくだけのハンドラです。(中では特に何もやりません)  
なおサイズはx86では割り込みベクタは0-255なので、サイズは最大256 * 8 = 2048byteになります。  
0x00-0x19については、CPUの例外(0除算、一般保護例外、ページフォールト、etc)になるので適切なハンドラを設定する必要があります。  
これらの処理がまだできていないので、ここではとりあえずデバッグのためのハンドラだけ設定しています。  
(ちなみにこれが呼ばれるとシリアルポートにベクタ番号を出力してOSは停止します)  

```
#define IDT_FLAG_INT_GATE 0x6
#define IDT_FLAG_D_32 1 << 3
#define IDT_FLAG_DPL_0 0 << 4
#define IDT_FLAG_DPL_1 1 << 4
#define IDT_FLAG_DPL_2 2 << 4
#define IDT_FLAG_DPL_3 3 << 4
#define IDT_FLAG_P 1 << 7

typedef struct IDT{
    uint16_t base_lo;
    uint16_t sel;
    uint8_t reserved;
    uint8_t flags;
    uint16_t base_hi;
} __attribute__((__packed__)) IDT;

typedef struct IDTR{
    uint16_t size;
    uint32_t base;
} __attribute__((__packed__))IDTR;


void set_idt(IDT *idt0, uint8_t vec_num, void (*handler)(void)){
    IDT *idt = idt0 + vec_num;
    idt->base_lo = (uint16_t)((uint32_t)handler & 0xffff);
    idt->base_hi = (uint16_t)((uint32_t)handler >> 16);
    idt->sel = GDT_SEGNUM_KERNEL_CODE * 8; //kernel code segment
    idt->reserved = 0;
    idt->flags = IDT_FLAG_INT_GATE | IDT_FLAG_D_32 | IDT_FLAG_DPL_0 | IDT_FLAG_P;
}

void init_idt(IDT *idt0, IDTR *idtr){
    void *handler = (void *)int_handler_null;
    for(int i = 0; i < 256; i++){
        set_idt(idt0, i, handler);
    }

    idtr->size = 256 * sizeof(IDT);
    idtr->base = (uint32_t)idt0;

    set_idt(idt0, 0x00, int00_handler);
    set_idt(idt0, 0x01, int01_handler);
    set_idt(idt0, 0x02, int02_handler);
    // 省略
    set_idt(idt0, 0x1e, int1e_handler);
    set_idt(idt0, 0x1f, int1f_handler);

    //作ったGDTを読み込む
    lidt((uint32_t)idtr);
}
```

lidtはアセンブラで記述しています。  
引数で指定されたIDTRのアドレスを読み込んで、litd命令に渡しているだけです。
```
;void lidt(uint32_t idtr)
global lidt
lidt:
    mov eax, [esp+4]
    lidt [eax]
    ret
```

`init_idt`を呼んで、IDTの初期化後に必要に応じて適切なハンドラを設定していきます。
```
//IDT初期化
init_idt((IDT *)IDT_ADDR, (IDTR *)IDTR_ADDR);

//適切なハンドラを設定していく
// int20(タイマ割り込み)
set_idt((IDT *)IDT_ADDR, 0x20, int20_handler);
// int24(シリアルポート割り込み)
set_idt((IDT *)IDT_ADDR, 0x24, int24_handler);
```


## TSS
TSS(Task State Segment)は、タスクの状態を記録するためのデータ構造です。  
TSSは、TSS Descriptorを通じて参照されます。  
TSS Descriptorは、GDTのエントリとして配置されます。  
  
TSSはハードウェアでタスクスイッチを行うために使用されますが、近代的なOSではほとんどこの機能は使われていないようです。  
一方で、権限レベルを切り替える際の、スタック切り替えのために用いられます。  
割り込み発生時には、現在設定されているTSSが参照され、遷移先の権限レベルに応じてTSSで指定されるスタックへの切り替わりが行われます。  

### TSSの構造
TSSは以下のような構造になっていますが、ハードウェアタスクスイッチを利用しない場合、設定が必要なのは`SS0`と`ESP0`のみです。  
それ以外については省略します。
```
31            15            0
+---------------------------+
|            SSP            |   0x68 byte
+-------------+-------------+
|    IOPB     |   reserved  |   0x64 byte
+-------------+-------------+
|   reserved  |     LDTR    |   0x60 byte
+-------------+-------------+
|   reserved  |      GS     |   0x5c byte
+-------------+-------------+
|   reserved  |      FS     |   0x58 byte
+-------------+-------------+
|   reserved  |      DS     |   0x54 byte
+-------------+-------------+
|   reserved  |      SS     |   0x50 byte
+-------------+-------------+
|   reserved  |      CS     |   0x4c byte
+-------------+-------------+
|   reserved  |      ES     |   0x48 byte
+-------------+-------------+
|            EDI            |   0x44 byte
+---------------------------+
|            ESI            |   0x40 byte
+---------------------------+
|            EBP            |   0x3c byte
+---------------------------+
|            ESP            |   0x38 byte
+---------------------------+
|            EBX            |   0x34 byte
+---------------------------+
|            EDX            |   0x30 byte
+---------------------------+
|            ECX            |   0x2c byte
+---------------------------+
|            EAX            |   0x28 byte
+---------------------------+
|           EFLAGS          |   0x24 byte
+---------------------------+
|            EIP            |   0x20 byte
+---------------------------+
|            CR3            |   0x1c byte
+-------------+-------------+
|   reserved  |     SS2     |   0x18 byte
+-------------+-------------+
|           ESP2            |   0x14 byte
+-------------+-------------+
|   reserved  |     SS1     |   0x10 byte
+-------------+-------------+
|           ESP1            |   0x0c byte
+-------------+-------------+
|   reserved  |     SS0     |   0x08 byte
+-------------+-------------+
|           ESP0            |   0x04 byte
+-------------+-------------+
|   reserved  |    LINK     |   0x00 byte
+-------------+-------------+
```
ss0: 特権レベル0に権限が変更されたときに切り替える先のスタックのセグメントセレクタ  
esp0: 特権レベル0に権限が変更されたときに切り替える先のスタックの頂点のアドレス  

### TSS Descriptorの構造
TSS Descriptorは、GDTのエントリの一つであり、TSSのアドレスを示すのに使われます。  
詳細は詳細は[GDT](https://github.com/kamaboko123/uroboros/wiki/GDT)のページを参照してください。  
基本的な構造はSegment Descriptorと同じですが、Sフラグを1にセットする必要があります。  
Sフラグが1のとき、Segment Descriptorは、システムセグメントと呼ばれる特殊なセグメントとして扱われます。  
TSSもシステムセグメントのひとつで、他にもコールゲートやトラップゲートなどがあります。  
システムセグメントのうちどの種別なのかはtypeフィールドで区別され、32bit TSSの場合は9(1001)です。  
また、baseにはTSSのアドレス、limitにはTSSのサイズを入れるだけです。  

### TR
TR(Task Register)は現在のTSSを示すTSS Descriptorを保持しているレジスタです。  
TSS DescriptorはGDT内に配置され、TRでは対象のTSS DescriptorのGDTのセレクタ値を指定します。  

### TSSの初期化
GDTのセットアップのあとに実行される前提の関数です。  
tss0は、TSSへのポインタです。  
tss0_descがGDTのtss0を参照するTSS Descriptorへのポインタです。  
  
まず、TSS用のメモリを確保します。  
そして、初期化用関数に確保したTSSは用領域へのポインタ、TSS Descriptorへのポインタ、GDTRのポインタを渡します。  
```
//カーネルのセットアップ処理内で...
//TSS初期化
TSS32 *tss0 = (TSS32 *)kvmalloc(sizeof(TSS32));
init_tss(tss0, (GDT_SEG_DESC *)GDT_ADDR + GDT_SEGNUM_TSS0, (GDTR *)GDTR_ADDR);
```

```
#define GDT_IDT_HEAD_ADDR   0x00F00000
#define GDT_ADDR            GDT_IDT_HEAD_ADDR
#define GDT_SEG_COUNT 5                                                    
#define GDT_SEGNUM_TSS0     GDT_SEG_COUNT //TSS descripterはGDTの後ろに置く

#define GDT_SEGNUM_KERNEL_DATA 1
#define KERNEL_STACK_V      0x03000000

#define GDT_TYPE_TSS32 9

typedef struct TSS32{
    uint16_t link;
    uint16_t reserved0;
    
    uint32_t esp0;
    uint16_t ss0;
    uint16_t reserved1;

    uint32_t esp1;
    uint16_t ss1;
    uint16_t reserved2;

    uint32_t esp2;
    uint16_t ss2;
    uint16_t reserved3;

    uint32_t cr3;
    uint32_t eip;
    uint32_t eflags;
    uint32_t eax;
    uint32_t ecx;
    uint32_t edx;
    uint32_t ebx;
    uint32_t esp;
    uint32_t ebp;
    uint32_t esi;
    uint32_t edi;

    uint16_t es;
    uint16_t reserved4;
    uint16_t cs;
    uint16_t reserved5;
    uint16_t ss;
    uint16_t reserved6;
    uint16_t ds;
    uint16_t reserved7;
    uint16_t fs;
    uint16_t reserved8;
    uint16_t gs;

    uint16_t ldtr;
    uint16_t reserved9;
    uint16_t reserved10;
    uint16_t iopb;
    uint32_t ssp;
} __attribute__((__packed__)) TSS32;

void init_tss(TSS32 *tss0, GDT_SEG_DESC *tss0_desc, GDTR *gdtr){
    tss0_desc->limit_low =  sizeof(TSS32)  & 0x0000ffff;
    tss0_desc->limit_high = (sizeof(TSS32) & 0x000f0000) >> 16;
    tss0_desc->base_low =  (uint32_t)tss0  & 0x0000ffff;
    tss0_desc->base_mid =  ((uint32_t)tss0 & 0x00ff0000) >> 16;
    tss0_desc->base_high = ((uint32_t)tss0 & 0xff000000) >> 24;
    tss0_desc->type = GDT_TYPE_TSS32;
    tss0_desc->s = 0;   // 0=システムセグメント
    tss0_desc->dpl = 3;
    tss0_desc->p = 1;
    tss0_desc->avl = 0;
    tss0_desc->zero = 0;
    tss0_desc->db = 0;  //TSSの場合はビジーフラグ(このTSSが選択されていると立つ？)
    tss0_desc->g = 0;   //0=limitはbyte単位、1=limitは4KB単位

    tss0->esp0 = KERNEL_STACK_V;
    tss0->ss0 = GDT_SEGNUM_KERNEL_DATA << 3;
    
    //GDTRの更新
    gdtr->size += sizeof(GDT_SEG_DESC);
    lgdt((uint32_t)gdtr);

    //tss読み込み
    //GDTのオフセットで指定
    ltr(GDT_SEGNUM_TSS0 << 3);
}
```
ltrはアセンブラで記述します。
```
;void ltr(uint32_t tss0)
global ltr
ltr:
    mov eax, [esp + 4]
    ltr ax
    ret
```

TSS Descriptorは、Segment Descriptorと構造は同じなので、構造体は使いまわしています。  
baseでTSSのアドレス, limitでTSSのサイズを設定します。  
注意すべきはSフラグで、TSSの場合は0(このSegment Descriptorをシステムセグメントとして扱う)をセットする必要があります。  
  
TSSには、`ESP0`と`SS0`のみを設定すればOKです。  
最低限これが設定されていれば、割り込み時のスタックの切り替えはできます。  
  
TSS DescriptorとTSSの設定ができたら、GDTRとTRに反映させます。  
TSSの追加により、GDTエントリが追加されたので、GDTのサイズを1エントリ分増加させます。  
TRレジスタには、GDT上のTSSのセレクタ値を設定します。  

##### 補足: TRとハードウェアタスクスイッチ
TRは現在使用中のTSS Descriptorが入るだけであり、TRレジスタにセレクタ値を入力しただけでは、タスクスイッチは発生しません。  
ハードウェアタスクスイッチを使う場合でも同様です。  
ハードウェアタスクスイッチを行いたい場合は、切り替え先のTSSを示すTSS Descriptorを指定して、farjmpを行います。  
(この場合、`ESP0`, `SS0`以外のTSSのデータについても適切に初期化しておく必要があります)

## 割り込みハンドラ
割り込みハンドラで何をやるべきかを理解するためには、まず割り込み発生時にCPUが何を行うかを知る必要があります。  
割り込み発生時にCPUが行うのは、主に権限レベルの移行、スタックへいくつかのレジスタの保存などです。  

### 割り込み発生時のCPUの動作
1. ユーザーランド(ring3)でコードの実行中に割り込みが発生
2. (ソフトウェア割り込みの場合)特権レベルの確認
3. ring0に権限変更
4. TRに設定されているGDTのoffsetから、現在のTSSを参照する。TSSに含まれるESP0とSS0をそれぞれespとssに書き込む。(カーネル(ring0)が使うスタックへの切り替え)
5. 切り替え先のスタック(カーネルのスタック)に、復帰に必要なデータ(割り込み発生前の状態に関するデータ)がpushされる
6. 割り込みハンドラの実行
7. (割り込みハンドラ終了後のiret命令で) 5で保存したデータを使って元の処理に戻る

#### 割り込み発生時のスタック
割り込みが発生すると、CPUは割り込みハンドラにジャンプしますが、その際にいくつかのデータをスタックに積みます。(上記のステップのうち5の動作)  
```
|             | ↑ Top of stack(lower address)
|             |
|             |
+-------------+
|error_code(*)| <- esp after interrupt
+-------------+
|  eip        |
+-------------+
|  cs         |
+-------------+
|  eflags     |
+-------------+
|  esp (*)    |
+-------------+
|  ss  (*)    |
+-------------+
|             |  <- esp before interrupt
|             |
|             | ↓ Bottom of stack(higher address)
```
`esp` と `ss` がスタックに積まれるかどうかは、割り込み前後で特権レベルが変化したかどうかによって変わります。  
DPL(Descriptor Privilege Level=割り込み発生時に実行するコードの特権レベル)と、CPL(Current Privilege Level=割り込み発生前に実行していたコードの特権レベル)が異なる場合は、`esp`と`ss`がスタックに積まれます。  
これは、割り込み発生時に特権レベルが昇格することがあり、そのあとに適切に元の処理に戻るために必要になってくるからです。  
  
ハードウェア割り込みの場合、現在実行中のコードの特権レベルに関わらず、割り込みハンドラはDPL=0(ring0, カーネルの特権レベル)で実行されます。  
この際に、IDTおよびにTSSの設定をもとに、スタック(`esp`と`ss`)の切り替えも行われます。  
このとき、スタックも切り替える必要があるのは、一般的にユーザーランドのプロセスのスタックと、カーネルのスタックは一般的に別になっているためです。  
割り込み復帰時には、スタックをもとに戻すためにはどこかに、`esp`と`ss`をどこかに記録しておく必要があり、その記録先が上記のスタックへのpushになります。  
  
例えばring3(一般的なアプリケーション)の権限でプログラムを実行していた際に、ハードウェア割り込みが発生しカーネルに処理が移ったとします。  
このとき、ハードウェア割り込みはring0で実行されるため、特権レベルがring0に移ります。  
それに伴って、スタックも元のアプリケーションからカーネルのスタックへ切り替えが行われます。  
(どの権限レベルを使用するかや、カーネルのスタックのアドレス指定はIDT, TSSで指定されます)  
このとき、割り込み発生前の`ss`と`esp`が切替後のスタックにpushされます。  
`iret`命令で、元の処理に戻る際に、権限レベルが変化していた場合(`cs`がCPLと異なる場合)は、必要に応じてこれらの値をpopして戻してくれます。  
  
また、`error_code`についても一部の割り込みが発生したときにCPUにより自動的にpushされます。  
error_codeは、例外によるで使用され、その例外が発生した要因や例外の詳細を示すために使用されます。  
  
#### iret命令
`iret`命令は、割り込み時にスタックにpushされている値をpopし、それぞれレジスタに書き戻し、割り込みが発生する前の処理に戻します。  
iret命令は、一つの命令で以下を行います。  
- `eip`と`cs`を書き戻す(そのコードセグメント:アドレスにfar jumpする)
- `esp`を書き戻す
  - csで参照されるセグメントの特権レベルが異なる場合は以下も行う
      - `esp`を下記戻す
      - `ss` を書き戻す
これにより、実行前のプログラムからすれば割り込み前後で、スタックや各種レジスタの状態に変化はなく、そのまま処理を続けることができます。  


### 割り込みハンドラの入り口(アセンブラ)
割り込みハンドラの基本的なコードは以下のようなものです。(この例では割り込み番号0x24=シリアルポート割り込み)  

```
global int20_handler
int20_handler:
    push 0
    push 0x20
    push ds
    push es
    push fs
    push gs
    pusha
    jmp all_interrupt

global all_interrupt
global all_interrupt_ret
all_interrupt:
    call int_handler
all_interrupt_ret:
    popa
    pop gs
    pop fs
    pop es
    pop ds
    add esp, 8
    iret
```
まず最初に0をスタックにpushしていますが、これはダミーのデータです。  
前述の通り一部の割り込みではエラーコードがpushされる場合があります。  
エラーコードがある割り込みとそうではない割り込みで、データ構造をあわせるためにここでダミーのデータをpushしています。  
  
次に割り込み番号をスタックにpushします。  
uroborosでは、割り込みを受けると割り込み番号にかかわらず、いったん`int_handler`というCで書かれた関数に飛ぶようにしています。  
`int_handler`は割り込み番号に応じて、適切な処理を呼び出す関数です。(後述)  
この関数内でどの割り込みの種類が来たのかを判別するためにここで割り込み番号をスタックに積んでいます。(`int_handler`には、後続の処理でpushされるレジスタ等を含んだ構造体を引数として渡すことになります)  
続いてセグメントレジスタと、すべての汎用レジスタとeflagsをスタックにpushします。  
これは割り込み発生時のレジスタの値を記憶しておいて、割り込み処理から元の処理に戻る際に元に戻すためです。  
もし、元の処理に戻った際にこれらのレジスタの値が割り込み処理の中で破壊されていると、元の処理が正常に行えなくなってしまいます。  
そして、`int_handler`関数を呼び出し、`int_handler`は内部で割り込み番号に応じた処理を行います。  
  
この`int_handler`関数から戻ってくると、スタック上に保存しておいたレジスタの値を逆順でpopして元のレジスタに戻していきます。  
最初に積んだダミーデータ(一部の例外の場合はエラーコードになります)と割り込み番号を破棄するため、スタックポインタを8byte分加算します。  
これで割り込みハンドラが呼ばれた直後の状態に戻りました。  
`iret`命令を呼ぶことで、元の処理に戻ることが出来ます。  

### 割り込みハンドラのメインの処理(C言語)
`int_handler`は割り込み番号に応じて、必要な処理を呼び出すだけの関数です。  
(色々関数を呼び出していますが、それらの関数の中身は他のページで説明しています。ここで重要なのは割り込み番号に応じて呼ぶ関数を分けているという点です。)  
割り込み番号や割り込み前の各種レジスタは、上述の割り込みハンドラによりスタック上に保存されています。  
つまり、これらの値は引数として受け取ることができます。

```
typedef struct IntrFrame{
    //low address(stack top)

    //pushed by pusha in int_handler
    uint32_t edi;
    uint32_t esi;
    uint32_t ebp;
    uint32_t org_esp; //original esp
    uint32_t ebx;
    uint32_t edx;
    uint32_t ecx;
    uint32_t eax;

    //pushed by int_handler
    uint16_t gs;
    uint16_t padding1;
    uint16_t fs;
    uint16_t padding2;
    uint16_t es;
    uint16_t padding3;
    uint16_t ds;
    uint16_t padding4;
    uint32_t intrnum;

    //pushed by hardware when interrupt
    //these data are used for return from interrupt handler

    uint32_t error; //一部の割り込み時にはerror codeがpushされる
    uint32_t eip; // return address is used by iret
    uint16_t cs;  // return code segment is used by iret
    uint16_t padding5;
    uint32_t eflags; //store flags register

    //these data are pushed if interrupt occred when user mode
    uint32_t esp;
    uint16_t ss;
    uint16_t padding6;
} IntrFrame;

void int_handler(IntrFrame iframe){
    if(iframe.intrnum == PIC_INTR_VEC_BASE + PIC_IRQ0){
        // timer
        tick_timer();
        //先にEOIを送っておく
        //スケジューラを呼ぶとコンテキストスイッチが起こってしまうため
        pic_eoi(PIC_IRQ0);

        //タスクスイッチ用のタイマが発火したらスケジューラを呼び出してタスクを切り変える
        if(!q8_empty(sys->task_timer)){
            q8_de(sys->task_timer);
            sched_handler();
        }
    }
    else if(iframe.intrnum == PIC_INTR_VEC_BASE + PIC_IRQ4){
        // COM1
        int_handler_serial();
        pic_eoi(PIC_IRQ4);
    }
    else if(iframe.intrnum <= 0x1f){
        char str[64];
        sprintf(str, "\n!! EXCEPTION INT: 0x%02x !!\n", iframe.intrnum);
        serial_putstr(str);
        for(;;) io_hlt();
    }
    else {
        int_handler_null();
    }
}
```
