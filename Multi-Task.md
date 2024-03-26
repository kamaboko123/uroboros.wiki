ユーザーランドで動作するプロセスはまだ実装されていないので、カーネルのマルチタスクについて記載します。  
  
Uroborosのマルチタスク実装はxv6のコンテキストスイッチを参考(というかほぼそのまま)にしています。  
xv6のコンテキストスイッチについてはインターネット上にたくさんの参考情報があるので、このページで分かりにくいところは、xv6のコンテキストスイッチについても調べてみると良いでしょう。  
  
このページを理解するには、事前に以下のページを読んでおくことをお勧めします。  
- [Memory Allocation](https://github.com/kamaboko123/uroboros/wiki/Memory-Allocation)
- [Interrupt](https://github.com/kamaboko123/uroboros/wiki/Interrupt)
- [Timer](https://github.com/kamaboko123/uroboros/wiki/Timer)


## タスク管理

### プロセス関連
uroborosではタスクの管理のために以下のような構造体を使用しています。  
後述するタスク切換えを読む前に、これらの構造体を理解しておく必要があります。  
```
#define PROCESS_NAME_LENGTH 16
typedef struct Process{
    IntrFrame *iframe;
    Context *context;
    uint8_t *stack;
    ProcessStatus status;
    char name[PROCESS_NAME_LENGTH];
} Process;
```
Uroborosではタスクを「プロセス」で管理しています。  
LinuxなどのOSでも、OSが管理するプログラムの実行単位としてプロセスという名前が使用されます。  
OSなどによってこれらの言葉の定義は異なると思いますが、Uroborosでは以下のように区別しています。  
タスク: 実行される処理・プログラムそのもの  
プロセス：OSによって管理されるタスクの単位。プログラムだけでなく管理情報も含む。  
OSがタスクを管理するためには、そのタスクの状態やメモリ領域も管理する必要があります。そのためUroborosでは管理対象のタスクをプロセスと呼ぶことにしています。  
とはいえ、プロセス=タスクと理解しても、あまり支障はありません。  
  
上記はプロセスを管理するための構造体であり、ここにはプロセスの状態や、そのプロセスが使用しているメモリに関する情報が入っています。  
現在はカーネルとして動作するタスクしかないので、ページテーブルは管理していませんが、将来的にユーザーランドが追加されるとここでページテーブルも追加されるはずです。  
ProcessStatusはプロセスの状態を示すEnumです。
```
typedef enum ProcessStatus{
    NOALLOC,    // 未割り当て
    INIT,       // 割当済み
    RUNNABLE,   // 実行可能
    RUNNING,    // 実行中
    NOSCHED,    // スケジューラによりスケジュールされない
    EXIT        // 終了(破棄可能)
} ProcessStatus;
```

`IntrFrame`は割り込みにより作られるスタック上のデータを表す構造体です。  
詳しくは後述しますが、切り替え先としてタスクとしてプロセスが選ばれて、実行状態に戻る際に使用されます。  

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
```

`Context`は文字通りコンテキストを保存しておくための構造体です。  
これも後述しますが、コンテキストスイッチの際に、実行中タスクのコンテキストを保存するために使用されます。  
(コンテキストはプロセスのスタック上に生成され、Process構造体のcontextはそのスタック上のコンテキストの位置を記録するために使用されます)  
実際にはコンテキストとは、この構造体だけでなく、この構造体が指すスタック上のデータ全体(この構造体のさらに下にあるデータも含む)を指します。  
```
typedef struct Context{
    //low address(stack top)
    //eaxやebxはここでは保持不要
    //context_switchが呼ばれる際に（必要であれば）スタックに保存されている
    uint32_t edi;
    uint32_t esi;
    uint32_t ebx;
    uint32_t ebp;
    uint32_t eip;
} Context;
```

#### スケジューラ関連
スケジューラは、タスク切換えの際に次のタスクを決定する役割を担うプログラムです。  
現在実行中のタスク(プロセス)に関する情報や、それを含む管理対象のプロセスすべての情報にアクセスできる必要があります。  
以下に示すのは、スケジューラが利用する構造体です。  
```
typedef struct Cpu{
    Process *proc;
    Scheduler sched;
} Cpu;

#define PROCESS_COUNT 16
typedef struct Scheduler{
    Process *sched_proc;
    Process proc[PROCESS_COUNT];
} Scheduler;
```
`Cpu`構造体は、CPUコアごとに作られる構造体です。  
ただしUroborosでは現在はシングルコアしかサポートしていないので、１つしか作成されません。  
`proc`は、現在実行中のプロセスへのポインタです。  
`sched`はスケジューラの情報が入ります。  
  
`Scheduler`構造体は、スケジューラが管理する情報が入る構造体です。  
これはシステム上に１つだけ作成されます。  
`sched_proc`は、スケジューラプロセスへのポインタです。  
Uroborosではスケジューラも１つのプロセスとして管理しており(扱いは少し特殊)、スケジューラのコンテキスト管理に使用されます。  
`proc`は、管理対象のProcess構造体の配列です。
Uroborosでは、作成可能なプロセスの数は有限になっており、プロセス作成の要求があるとここの要素からプロセスを割り当てて、スケジューラによって管理されます。    

## タスク切換え
### 基本的な考え方
マルチタスクOSでは、複数のタスク(プログラム)を並列に処理するため、タスクの切り替えを行う必要があります。  
タスクはそれぞれスタック領域やヒープ領域を持っており、実行中にはレジスタの値も書き換えながら処理を実行しています。  
マルチタスクにおいて重要になるのは、これら各タスクの切替時に情報を保存し、復帰させる仕組みです。  
このタスク切り替えの動作のことをコンテキストスイッチと呼びます。  
  
タスクのプログラム自身が意識しているものは、プログラムポインタ、汎用レジスタ、スタック領域、ヒープ領域などです。  
これ以外にもOSはセグメントレジスタなどを管理しています。  
これらのタスク固有の情報をまとめて「コンテキスト」と呼びます。  
タスクの切替時には、現在実行中のタスクのコンテキストをどこかに保存しておけば、タスクを中断することができます。  
次に再びそのタスクを実行する際には、保存しておいたコンテキストを戻せば良いわけです。  
これを複数のタスクで行うことで、マルチタスクが実現できます。  
  
マルチタスクは、大きく分けると、一定時間ごとにOSに強制的に制御が移ってタスクを切り替える方式と、実行されているタスク自身がOSに処理を返し他のタスクに切り替えを行う方式があります。  
前者はプリエンプティブマルチタスクと呼ばれます。(Linuxはこの方式です)  
Uroborosでのマルチタスクもプリエンプティブマルチタスクです。  
一定時間ごとに発生するタイマ割り込みにより、OS(正確にはスケジューラ)に制御が移り、OSは現在実行中のタスクの状態（コンテキスト）を保存します。  
そのあと、次のタスクを選択して、タスクの状態(コンテキスト)の復帰を行って、タスク切り替えを行います。  

また、x86ではTSSを利用したハードウェアタスクスイッチが利用できます。  
Uroborosではハードウェアタスクスイッチは採用せず、ソフトウェアタスクスイッチで実装しています。  
なので、このページではソフトウェアタスクスイッチについて説明しています。
  
#### 補足:　ハードウェアタスクスイッチ
30日OS自作入門のHariboteOSでは、ハードウェアタスクスイッチを利用してタスク切換えを行っています。  
Uroboros自体は、HariboteOSを参考にしている部分が多いですが、タスク切換えについてはソフトウェアタスクスイッチを採用しています。  
  
ハードウェアタスクスイッチ自体の利用は、ソフトウェアタスクスイッチと比較すると簡単です。  
特にスタックの動作やコンテキストの保存について深く考える必要もなく、TSSを適切に設定していればタスクスイッチ自体はCPUにお任せできます。  
1つのTSSが1つのタスクに対応しており、TSSにはコンテキストが保存されています。  
タスクを切り替えるときには、farjmpで対象のTSSを参照しているTSS Descriptorのセレクタ値を指定します。  
あとは勝手にCPUがタスク切換えを行ってくれます。  
現在実行中のタスクについては、現在のTRで指定されるTSS Descriptorが参照しているTSSにコンテキストが保存されます。  
そして、CPUが切り替え先のTSSからコンテキストを取り出して、タスクスイッチが行われます。  

#### 全体像
タスクの切り替えでは、スケジューラ(`shced()`)と、コンテキストスイッチ(`context_swicth()`)が重要になります。  
  
スケジューラは、次に実行するタスクを決定する処理です。  
(ちなみにUroborosではスケジューラ自体もタスクの1つとして管理されます。)  
コンテキストスイッチは、実際にタスクの切り替えを行う処理です。  
  
タスクの切り替え時には2回のコンテキストスイッチが発生します。  
あるタスクの実行中にタイマ割り込みが入ると、割り込みハンドラを通じて、まずはスケジューラにタスクの切り替えが行われます。  
このときに最初のコンテキストスイッチが発生します。  
切り替え先のタスクであるスケジューラは、次に実行するタスクを決定し、決定されたタスクを次の実行タスクとしてタスク切替えを行います。  
ここで、2回目のコンテキストスイッチが発生します。  
  
そして、切り替え先のタスクも実行中にタイマ割り込みが入ると、スケジューラにタスクが切り替わって～を繰り返し、次々に処理するタスクが切り替わってマルチタスクが実現されます。  
![context_switch_overview](https://github.com/kamaboko123/uroboros/wiki/img/context_switch_overview.png)

  
タスク実行中にタイマ割り込みが発生したところから、実際に次のタスクへ切り替えが行われるまでを順番に追っていきましょう。  
(タスクの初期化・実行については、このページの後半で説明します)

#### タイマ割り込みによるタスク切り替えの入口
タスク切換えの始まりはタイマ割り込みです。  
割り込みについての詳細は、[Interrupt](https://github.com/kamaboko123/uroboros/wiki/Interrupt)のページを参照してください。  
  
ある処理(タスク)が実装されているときに割り込み発生すると、スタックは下記のようになっています。  
割り込み前発生前にはタスクが実行されており、タスクのスタックの上に割り込みによるデータが積まれていきます。  
![interrupt_stack1](https://github.com/kamaboko123/uroboros/wiki/img/interrupt_stack1.png)
  
各割り込みハンドラ内でいくつかのデータがスタックに積まれ、IntrFrameが出来上がります。  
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
![interrupt_stack2](https://github.com/kamaboko123/uroboros/wiki/img/interrupt_stack2.png)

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
```
  
この状態から`int_handler()` 呼ばれます。  
`int_handler()`内では、タイマを処理を進めて、タスクスイッチに使用するタイマが作動すると、`sched_handler()`が呼ばれます。  
```
void int_handler(IntrFrame iframe){
    if(iframe.intrnum == PIC_INTR_VEC_BASE + PIC_IRQ0){
        // timer
        tick_timer();
        //先にEOIを送っておく
        //スケジューラを呼ぶとコンテキストスイッチが起こってしまうため
        pic_eoi(PIC_IRQ0);
        
        //タスクスイッチ用のタイマが発火したらスケジューラを呼び出してタスクを切り変える
        if(!q8_empty(SYSQ->task_timer)){
            q8_de(SYSQ->task_timer);
            sched_handler();
        }
    }
    // 省略
}
```
  
`sched_handler`では、現在実行中のプロセスの状態を変更(実行状態から実行可能状態に)し、`context_switch()`を呼んでスケジューラにタスクを切り替えます。  
```
void sched_handler(void){
    //現在動作中のタスクの状態を変更(このあと別のタスクに切り替えるので、RUNNABLEに)
    CPU->proc->status = RUNNABLE;
    //スケジューラにコンテキストスイッチ
    //スケジューラが次のタスクを決定して切り替える
    context_switch(&CPU->proc->context, CPU->sched.sched_proc->context);
}
```

ここまでで、スタックは以下のようになっています。  
![interrupt_stack3](https://github.com/kamaboko123/uroboros/wiki/img/interrupt_stack3.png)


#### コンテキストスイッチ
`context_switch`は、その名の通りコンテキストスイッチを行う関数です。  
タスクスイッチにおいて最も重要な関数です。  
タスクスイッチの際には、この関数が呼ばれて、現在実行中のタスクのコンテキストを保存し、次に実行するタスクのコンテキストを復元します。  

コンテキストの保存とは、現在実行中のタスクの状態(コンテキスト)を、Process構造体に記録することです。  
Porcess構造体のcontextは、Context型のポインタであり、これはスタックに積まれているコンテキストを指します。  
Context型の構造体には、いくつかのレジスタの値が存在していますが、実際のコンテキストはこれだけではありません。  
コンテキストとは、このContext構造体を頂点としたスタック上のデータ全体を指します。(このContext構造体の下にあるデータも含む)  
重要なのは、Context構造体に含まれるレジスタも重要ですが、最も大切なのは切り替え前のスタックの頂点のアドレスを保存するという点です。  
Context構造体の中身はスタック上の頂点からのいくつかのデータを管理しているだけに過ぎませんが、このContext構造体のポインタを通じて記憶しておくアドレスがスタックの頂点であることが重要です。  
  
次に実行するコンテキストの復元とは、切り替え先のタスク(Process構造体)のcontextから、レジスタに値を書き戻すことです。  
スタックのトップを示すレジスタ(esp)に、切り替え先タスクのスタックのトップアドレスを代入することで、次に実行するタスクのコンテキストが復元されます。  
  
第一引数では、古い(現在実行中のタスク)コンテキストのポインタポインタを受け取ります。  
ここには、現在実行中のタスクの`Process`構造体に含まれるContextへのポインタのポインタを渡します。  
なぜ、ポインタポインタなのかというと、`Process`構造体に含まれるContextへのポインタを変更する必要があるからです。  
単純にContext型のポインタを渡してしまうと、そこに入っているのはあくまでもContextのポインタ(メモリアドレス)です。  
Process構造体のメンバであるこのポインタが指している先を変更するためには、このメンバのポインタ(メンバ変数の型がContext *なので、その変数へのポインタはContext **)が必要になります。  

第二引数には、切り替え先のProcess構造体に含まれるContextへのポインタはを渡します。  
こちらは、参照先を変更する必要はないので、単純にContextへのメモリアドレス(ポインタ)を渡せばOKです。  

```
;void context_switch(Context **old_context, Context *new_context)
global context_switch
context_switch:
    mov eax, [esp + 4] ;old
    mov edx, [esp + 8] ;new
    
    ;struct Context
    push ebp
    push ebx
    push esi
    push edi

    ;switch task
    ;save old context
    mov [eax], esp
    ;restore new context
    mov esp, edx
    
    pop edi
    pop esi
    pop ebx
    pop ebp

    ret
```

実行前の状態は以下のようになります。  
切り替え元(task_a)のコンテキストは、割り込みハンドラからここに至るまでの処理と、この関数の中でスタック上に保存されます。  
また、切り替え先となるタスク(今回はスケジューラ)のコンテキストと、その場所はすでにProcess構造体に保存されているものとします。  
(割り込み等により、これ以前にスタック上に保存されたコンテキストがあるとします)
[![contex_switch1](https://github.com/kamaboko123/uroboros/wiki/img/context_switch1.png)](https://github.com/kamaboko123/uroboros/wiki/img/context_switch1.png)
  
まず引数の値を取得してレジスタに保存します。  
ここでは、eaxとedxを使用していますが、これらのレジスタを使うのも意味があります。  
Uroborosが使用している呼び出し規約cdeclでは、eaxとecxとedxは呼び出し先の関数で破壊しても良いことになっています。  
(破壊されると困る場合は、呼び出し元でスタック上に保存されており、戻った先で復帰される)  
なので、ここではこの関数内で自由に利用できるeaxとedxを使用しています。  
eaxには、第一引数=切り替え前のタスクのコンテキストを保持しているProcess構造体のメンバへのポインタが入ります。(&Process->context)  
edxには、第二引数=切り替え先のタスクコンテキストを保持しているProcess構造体のメンバの値が入ります。(Process->context)
[![contex_switch2](https://github.com/kamaboko123/uroboros/wiki/img/context_switch2.png)](https://github.com/kamaboko123/uroboros/wiki/img/context_switch2.png)
  
  
次にいくつのかのレジスタをスタック上に保存します。(1)  
ここで保存されるレジスタは、呼び出し規約において、呼び出し先の関数で破壊が許されていないレジスタ郡です。(破壊した場合は戻してから元の関数に戻る必要がある)  
これらのレジスタは、コンテキストスイッチのあとに破壊されてしまうと、呼び出し元に戻ったときに問題が発生するため、保存しておく必要があります。  
これらのレジスタの保存よりスタック上に作られるデータがContext構造体になり、`context_swicth`により切り替えが行われるコンテキストとはまさにこれです。(広義にはContext構造体の下にあるスタック全体を含む)  
ここで保存したレジスタは、再び`context_switch()`により、このタスクのコンテキストが復元される際にレジスタに書き戻されます。  
  
保存していない、eax, ecx, edxは破壊された状態で呼び出し元(`int_handler`)に戻ったとしても問題ありません。  
必要であれば、`context_switch()`が呼ばれる前にスタック上に保存されているからです。  
  
次に、切り替え元タスクのコンテキストの場所を、切り替え元タスクのProcess構造体に保存します。(2)  
保存先は、Process構造体のcontextメンバへのポインタであり、引数により渡された値です。先ほどeaxにコピーしてきました。  
間接参照で、eaxが指すアドレスにスタックのトップアドレスを書き込むことで、スタックのトップアドレスを保存します。(これでコンテキストの場所がProcess構造体に記録されたことになります)  
[![contex_switch3](https://github.com/kamaboko123/uroboros/wiki/img/context_switch3.png)](https://github.com/kamaboko123/uroboros/wiki/img/context_switch3.png)
  
  
新しいコンテキストを復元します。  
まずは、スタックのトップアドレスを変更します。(3)  
edxには、切り替え先タスクのコンテキストを保持しているProcess構造体のメンバの値が入っています。(これも引数で渡された値です)  
ここで、espにedxを代入することで、スタックのトップアドレスを変更します。  
これにより、次に実行するタスクのコンテキストが復元されます。  
(このコンテキストは、スタック上に保存されているため、スタックのトップアドレスを変更することで、次に実行するタスクのコンテキストが復元される)  
  
最後に、保存していたレジスタをスタックからポップします。(4)  
これにより、スタック上に保存されていたコンテキストが復元され、次に実行するタスクのコンテキストが復元されます。  
このコンテキストは、切り替え先のタスクが、以前のコンテキストスイッチの際に(1)(2)の動作によりスタック上に保存していたものです。  
これで、次に実行するタスクのコンテキストが復元され、タスク切り替えが完了します。  
[![contex_switch4](https://github.com/kamaboko123/uroboros/wiki/img/context_switch4.png)](https://github.com/kamaboko123/uroboros/wiki/img/context_switch4.png)
  
  
残るはret命令だけです。ret前の状態は以下のようになります。
[![contex_switch5](https://github.com/kamaboko123/uroboros/wiki/img/context_switch5.png)](https://github.com/kamaboko123/uroboros/wiki/img/context_switch5.png)

ここからretを実行するとどうなるでしょうか？  
まず、スタックポインタ(esp)は、すでに切り替え先のスタックに切り替わっています。  
この状態でretを実行すると、**切り替え先のタスクのスタックで**4byteがpopされます。  
この4byteは関数のリターンアドレスとして利用されるため、このアドレスにジャンプします。  
では、このアドレスはどこを指しているのかというと、`context_switch`を呼び出した`sched_handler`内のアドレスです。  
同様に、`sched_handler` -> `int_handler` -> `int20_handler`(`all_interrupt_ret`) -> `iret` と呼び出し元に戻っていくと、割り込みハンドラから切り替え先のタスクに戻ります。  
この呼び出し元に戻る過程でスタック上に保存されている、レジスタの値などが復元されていきます。  
前述の通り、スタックは次に実行されるタスクをのものに切り替わっているので、このスタック上に保存されている値が復元されることで、次に実行するタスクのコンテキストが復元されます。  
そして最後に、割り込みハンドラ内でiret命令が実行されると、切り替え先のタスクの途中から実行が再開されます。  
割り込みハンドラの復帰については、[Interrupt](https://github.com/kamaboko123/uroboros/wiki/Interrupt)のページを参照してください。  
  
今回は例としてスケジューラへのコンテキストスイッチを説明しました。  
このあと、スケジューラが次に実行するタスクを決定し、そのタスクに対してコンテキストスイッチを行います。  
スケジューラから、通常のタスクへのコンテキストスイッチも、ここで説明したコンテキストスイッチと同様の手順で行われます。  
スケジューラも１つのタスクとしてProcess構造体で管理しているのは、このためです。  
コンテキストスイッチに注目すれば、通常のタスクもスケジューラタスクも全く同じ手順で切り替えが可能です。  


#### スケジューラ
スケジューラは、次に実行するタスクを決定し、実際にタスクの切り替えを行います。  
Uroborosにおけるスケジューラは、`sched`という関数で、以下のように単純なループで次の実行可能なプロセスにコンテキストスイッチを行うものです。  

```
void sched(void){
    Process *proc = NULL;
    while(true){
        for(int i = 0; i < PROCESS_COUNT; i++){
            //次に実行するタスクを決定する
            proc = &CPU->sched.proc[i];
            //RUNNABLEなプロセスを選ぶ
            //スケジューラ自体もプロセスだが、スケジューラはNOSCHEDという特殊な状態を持つのでここでは選ばれない
            if(proc->status == RUNNABLE){
                //プロセスの状態を切り替える
                CPU->proc = proc;
                proc->status = RUNNING;
                //コンテキストスイッチ
                //このスケジューラ自体もタスクの1つなので、ここまでのコンテキストは保存される
                //(次のコンテキストスイッチでは、この後から復帰し、再びタスクの選択を行うところから）
                context_switch(&CPU->sched.sched_proc->context, proc->context);
                
            }
        }
    }
}
```

スケジューラは、本来は優先度に応じて、割り当て頻度を変えるなどすべきですが、現段階では単純にタスク一覧の配列上に並んでいる実行可能な次のタスクに切り替えています。  
  
プロセスの切り替えは、まずCpu構造体が管理している、現在実行中のプロセスを示すprocメンバを変更するところから始まります。  
次に、選ばれたプロセスの状態をRUNNINGに変更し、コンテキストスイッチを行います。  
`context_switch`は、前述の通り、古いコンテキストを保存し、新しいコンテキストを復元する処理です。  
この処理により、スケジューラから次に実行するプロセスに切り替えることができます。  
  
ここで重要なのは、スケジューラ自身のコンテキストも、プロセスのコンテキストと同様にスタック上に保存されているということです。  
スケジューラは、無限ループの中でプロセスを決定しますが、このループが毎回最初から始まってしまうと、常に同じプロセスが選ばれてしまいます。  
そこで、スケジューラ自身も他のプロセス同様に実行状態を保持し、コンテキストスイッチにより復帰できるようにすることで、ループの途中から再開して、すべてのプロセスが公平に選ばれるようになります。  

また、スケジューラ自体もプロセスとして管理されていますが、ここで特殊なのは、スケジューラ自身はスケジューラによって、切り替え先のタスクとして選ばれることはないという点です。  
なぜならスケジューラがスケジューラ自身を選ぶことは、無限ループに陥るためです。  
スケジューラは、NOSCHEDという特殊な状態を持つことにより、スケジューラ自身が選ばれることを防いでいます。(スケジューラはRUNNABLEなプロセスの中から次に実行するプロセスを選ぶ)  


#### 補足など

##### 各タスクのコンテキストに保存される情報
各タスクのコンテキストは、スタック上に保存されます。  
スタック上には、割り込みハンドラや、そこから呼び出される関数のローカル変数、関数の引数、戻りアドレスなどが積まれています。(コールスタック)  
コンテキストスイッチが終わったあとに、切り替え先のスタックでret命令が実行されると、「切り替え先のタスク実行中に発生した割り込みハンドラから始まるコールスタック」の最後にあるret命令が実行されます。  
そして次々に、コールスタックを遡っていき、最終的には割り込みハンドラのスタックフレームにたどり着いて、iret命令により割り込みハンドラから元のタスクに戻ります。  
  
なお、タスクの初期化時には、`context_switch`関数のretから、タスクの開始ができるようにスタックを初期化する必要があります。  
後述しますが、Uroborosでは、開始したいタスクがあたかも割り込みを受けてコンテキストの切り替えが発生した状態になっているかのように、スタックを初期化しています。  

##### タスク切換え中の割り込み
コンテキストスイッチの際には、割り込みが禁止されている必要があります。  
これは、コンテキストスイッチ中に割り込みが発生すると、割り込みハンドラが実行され、コンテキストスイッチが中断されてしまうためです。  
そもそもUroborosでは、ネストした割り込みはサポートしていません。  
また、割り込み発生時には、自動的に割り込みが禁止され、明示的に割り込み許可を行うまで割り込みが許可されません。  
なので、コンテキストスイッチ中に割り込みが発生することはありません。
タスクの切り替えが完了し、元の処理に戻る際にはiret命令により、スタック上に保存されているEFLAGSのIFビットが復元されます。  
これにより、もともとのタスクが割り込みを許可していた場合は、割り込みが許可されます。  
(なおスケジューラは割り込みを許可していません)


## マルチタスクの初期化と新規プロセスの作成

### マルチタスクの初期化
マルチタスク関連の構造体の初期化を行います。  
各構造体については、このページ上部を参照してください。  
`init_mtask`関数では、CPU構造体の初期化を行います。  
CPU構造体は、各タスクの状態を管理するための構造体であり、プロセスの状態や、スケジューラの情報を保持しています。  
  
まずは、CPU構造体用にメモリを確保します。  
そして、プロセスの状態を管理するための構造体であるProcess構造体の初期化を行います。  
そのあと、`init_sched_proc`関数を呼び出して、スケジューラの初期化を行います。  

```
void init_mtask(void){
    CPU = (Cpu*)kvmalloc(sizeof(Cpu));
    for(int i = 0; i < PROCESS_COUNT; i++){
        CPU->sched.proc[i].status = NOALLOC;
    }

    init_sched_proc();
}
```

`init_sched_proc`関数は、スケジューラの初期化を行う関数です。  
コンテキストスイッチで説明したように、スケジューラもプロセスとして管理されています。  
まずは、`proc_alloc()`関数でスケジューラ用のProcess構造体を確保し、`ktask_init`関数でスケジューラの初期化を行います。  
`proc_alloc()`関数と`ktask_init`関数については、後述します。  
  
ktask_init関数は、Process構造体の初期化を行う関数ですが、これは通常のタスクをプロセスとして初期化するための関数です。  
スケジューラは、通常のタスクとは少し異なる初期値を保つ必要があるため、`ktask_init`関数により初期化されたPorcess構造体からいくつかの値を変更しています。  
まず、スケジューラ実行中に割り込みが入るのを避けるため、eflagsのIF(割り込み許可フラグ)が立たないようにします。  
この時点では、スケジューラはまだ実行されていないため、eflagsの他の値も0で問題ないので、とりあえず0にしています。  
次に、スケジューラはスケジューラ自身によって選択されないようにするため、スケジューラの状態を`NOSCHED`に変更します。  
`NOSCHED`は、スケジューラ自身が選ばれないようにするための特殊な状態です。(スケジューラの説明を参照)  
  
最後に、CPU構造体のsched_procメンバに、スケジューラのProcess構造体を設定します。  
CPU構造体には、スケジューラタスクを管理するためのsched_procメンバがあるので、ここにスケジューラのProcess構造体を設定します。  

```
void init_sched_proc(){
    Process *p;
    p = proc_alloc();
    ktask_init(p, "sched", (uint32_t)sched, 0);
    //スケジューラ内で割り込みが入るのを避ける
    p->iframe->eflags = 0;
    //スケジューラはスケジューラ自身によって選択されないようにする
    p->status = NOSCHED;
    //CPU構造体でスケジューラのタスクを管理する
    CPU->sched.sched_proc = p;
}
```

### 新規プロセス(タスク)の作成

#### Process構造体の確保
新規プロセスを作成するためには、Process構造体を確保する必要があります。  
Process構造体の確保は、`proc_alloc`関数によって行います。  
  
`proc_alloc`関数は、Scheduler構造体で管理されているProcess構造体の配列を走査し、未割り当てのProcess構造体を探します。  
未割り当てのプロセスを発見すると、Process構造体の状態を`INIT`に変更し、そのProcess構造体へのポインタを返します。  
`INIT`は、Process構造体は割り当てられたが、まだ実行可能状態になっていない状態を示します。  
この状態のProcess構造体は、スケジューラによって次に実行するプロセスとしては選ばれません。  
この関数のあとで、割り当てられたProcess構造体に対して、`ktask_init`関数を呼び出して、Process構造体の初期化を行うことで、実行可能状態(RUNNABLE)になります。  

また、Process構造体の確保時には、割り込みが発生すると、Process構造体の状態が変更される可能性があるため、割り込みを禁止します。  
最初に現在の割り込み許可状態を取得し、割り込みを禁止します。  
Process構造体の確保が終わったら、割り込み許可状態を元に戻します。  

```
Process *proc_alloc(void){
    bool iflag = load_int_flag();
    io_cli();
    Process *proc = NULL;
    for(int i = 0; i < PROCESS_COUNT; i++){
        proc = &CPU->sched.proc[i];
        if(proc->status == NOALLOC){
            proc->status = INIT;
            break;
        }
    }
    store_int_flag(iflag);
    return proc;
}
```

#### Process構造体の初期化
Process構造体の初期化は、`ktask_init`関数によって行います。
`ktask_init`関数は、Process構造体に名前やスタックの確保、割り込みフレームやコンテキストの初期化を行います。  
  
引数として、初期化するProcess構造体へのポインタ、タスク名、タスクの開始アドレス、引数のサイズ、タスクに渡す引数を渡します。  
まず、Process構造体にタスク名を設定します。  
  
スタック領域の確保を行います。  
このスタックは、最終的にこのタスクが利用するスタック領域になり、この関数の後続の処理では、タスクの開始に必要ないくつかのデータを設定していきます。  
Process構造体のstackメンバに、確保したスタック領域のアドレスを設定します。  
これはタスクの終了時に、確保したスタック領域を解放するために必要です。  
  
ここからはスタック上に必要なデータを設定していきます。  
スタックポインタの計算用にspという変数を用意し、スタックのトップアドレスを管理します。  
  
タスクに渡す引数をスタックにコピーします。  
引数は、この関数の引数として渡されたもので、可変長引数として渡されれます。  
可変長引数の先頭アドレスを取得するために、｀arg_size`のアドレスを取得し、その次のアドレスを求めます。  
そしてそのアドレスからarg_size分をスタックにコピーします。  
関数呼び出しの際には、リターンアドレスがスタックに積まれる(ret命令が使用する)ため、その分の領域も確保しておきます。  
(今のところ終了時のハンドラを用意できてないので、リターンアドレスは0にしています)  

次に、割り込みフレームの初期化を行います。  
割り込みフレームについては、[Interrupt](https://github.com/kamaboko123/uroboros/wiki/Interrupt)のページを参照してください。  
割り込みフレームは、割り込みから復帰する際のレジスタの初期値を設定します。  
コンテキストスイッチで説明したように、コンテキストスイッチから復帰する際には、割り込みフレームに設定された値により、割り込みハンドラから復帰します。  
プロセスは初期状態では、割り込みを受けたわけではありませんが、コンテキストスイッチ(とそこから戻る`割り込みハンドラ`)から復帰できるように、あたかも割り込みがあったかのように割り込みフレームを設定します。  
この割り込みフレームは、コンテキストスイッチにより、スタック上に保存されるため、スタック上に割り込みフレーム分の領域を確保して設定していきます。  
なお、この関数はカーネルタスクの初期化用なので、ユーザーランド割り込みの際にpushされるssとespはスタック上に積まないようにしています。  
(その分確保する領域を縮小しています)  
  
gs,fs,es,dsはカーネルのデータセグメントのセグメントセレクタを設定します。  
csはカーネルのコードセグメントのセグメントセレクタを設定します。  
eflagsは割り込みを有効にするため、IFビットを立てています。  
eipは、このプロセスの開始アドレスを設定します。(この関数の引数として渡されたタスクの開始アドレス)  
ebpは、このタスクの初期のスタックの底を設定します。  
基本的にタスクの開始アドレスとして、関数のエントリポイントを設定してれば、ここで設定したebpは使われることはありません。  
(関数の最初に、eboはespの値をコピーし、それを使用するため。将来的にカーネルタスク終了のハンドラを設定する場合は、この値が使われるかもしれません)  
  
次にContext構造体の初期化を行います。  
コンテキストスイッチで説明したように、Context構造体は:`context_switch`関数により作られる構造体です。  
Context構造体には、コンテキストスイッチで復元するためのレジスタの値が保存されます。  
(まだ実行されていないタスクなので、eipを除いてそれ以外のレジスタの初期値の設定は不要です)    
Context構造体は割り込みフレームの上に作ります。  
Context構造体には、`context_switch`の呼び出し元を示すメンバeipが存在します。  
eipは、`context_switch`のret命令が使用し、ここで指定した値のアドレスに戻ります。  
割り込みハンドラを通じて、タスクの実行を開始するため、ここでは割り込みハンドラからの復帰処理である`all_interrupt_ret`関数のアドレスを設定します。  
このラベルから始まるのは割り込みハンドラからの復帰処理です。  
これまでのスタックのセットアップにより、割り込みハンドラからの復帰処理に必要な情報がスタック上に保存されており、タスクのエントリアドレスから処理を開始できるようになっています。  
(割り込みハンドラからの復帰処理については、[Interrupt](https://github.com/kamaboko123/uroboros/wiki/Interrupt)のページを参照してください)  

最後に、プロセスの状態を`RUNNABLE`に変更します。  
これにより、スケジューラによって次に実行するプロセスとして選ばれるようになります。

```
void ktask_init(Process *proc, char *name, uint32_t task_entry_addr, uint32_t arg_size, ...){
    bool iflag = load_int_flag();
    io_cli();
    
    //context_switchでprocが指定された場合に、あたかもタイマ割り込み処理から復帰するかのようにメモリを設定する
    //割り込み発生時には、IntrFrameで示すようにレジスタが退避される
    //そのあとcontext_swicthが呼ばれ、コンテキストの切り替えが行われる
    //すでに稼働しているプロセスでは上記のようにタスクスイッチを行うが、
    //これから稼働させるプロセスは上記の処理によってタスクスイッチが行えるようにメモリを整える必要がある
    //ここでは割り込みフレームや、コンテキストの初期化を行い、コンテキストスイッチにより、指定された関数から処理を開始できるようにする

    strncpy(proc->name, name, PROCESS_NAME_LENGTH);

    //サイズは仮
    uint8_t *task_stack = kvmalloc(KTASK_STACK_SIZE);

    //スタックポインタ計算用
    uint32_t sp = (uint32_t)task_stack + KTASK_STACK_SIZE;
    
    //確保したスタック用メモリを記録しておく(終了時に解放する)
    proc->stack = task_stack;

    // 引数をタスクのスタックにコピーする
    // 最初の引数のアドレスを取得
    uint8_t *arg_head = (uint8_t *)(&arg_size + 1);
    // タスクのスタックに引数をコピーする
    // (タスク側も引数として受け取るのでスタックポインタも更新する)
    memcpy((char *)sp - arg_size, (char *)arg_head, arg_size);
    sp -= arg_size;

    sp -= 4;
    *(uint32_t *)sp = 0x0000; // fake return address for task

    //割り込みのフレーム設定
    // ユーザーランドからの復帰ではないので、ssとespはスタック上に積まない(その分確保する領域を縮小)
    sp -= sizeof(IntrFrame) - 8;
    proc->iframe = (IntrFrame *)sp;
    //interrput frame
    proc->iframe->gs = GDT_SEGNUM_KERNEL_DATA << 3;
    proc->iframe->fs = GDT_SEGNUM_KERNEL_DATA << 3;
    proc->iframe->es = GDT_SEGNUM_KERNEL_DATA << 3;
    proc->iframe->ds = GDT_SEGNUM_KERNEL_DATA << 3;
    //デフォルトで割り込みは有効にしておく
    proc->iframe->eflags = 1 << 9;
    //割り込みからの戻り先は渡された関数
    //プロセスの開始アドレスになる
    proc->iframe->eip = task_entry_addr;
    proc->iframe->cs = GDT_SEGNUM_KERNEL_CODE << 3;
    //新しいスタックの底
    proc->iframe->ebp = (uint32_t)task_stack + KTASK_STACK_SIZE;
    
    //コンテキストの設定
    //espは実質的にここで設定される
    //context_switch内でespはproc->contextに切り替えられる
    //その後Context内に含まれるレジスタをpopして、iret20_retへ復帰する
    //iret20_retではproc->iframeで設定したように割り込みからの復帰が行われる
    sp -= sizeof(Context);
    proc->context = (Context *)sp;
    
    //まずは割り込みからの戻り処理に行く
    proc->context->eip = (uint32_t)all_interrupt_ret;

    proc->status = RUNNABLE;
    
    store_int_flag(iflag);
}
```

### プロセス(タスク)の終了
(ここはまだちゃんと考えられてないので、現時点でのアイデアだけです)
プロセス(タスク)の終了時の処理は、`ktask_exit`関数によって行います。  
```
void ktask_exit(){
    //実行中のタスクを終了させる
    
    //切り替え中にタスクスイッチしないように割り込みを無効化
    bool iflag = load_int_flag();
    io_cli();

    //Processを解放、スタックで割り当てていたメモリも解放
    //タスク内でvmallocしたメモリはタスク内で片付ける
    //ユーザーランドプロセスではなく、カーネルプロセスなのでこれでOK
    CPU->proc->status = NOALLOC;
    kvfree(CPU->proc->stack);
    
    store_int_flag(iflag);
    context_switch(&CPU->proc->context, CPU->sched.sched_proc->context);
}
```

`ktask_exit`関数は、実行中のタスクを終了させる関数です。  
タスクの中で呼び出すことを想定しています。  
  
プロセスの状態を`NOALLOC`に変更し、スタックで確保していたメモリを解放します。  
そのあと、再びスケジューラに切り替えるため、`context_switch`関数を呼び出します。  
終了するプロセスのコンテキストも保存されますが、特に意味はありません。  
状態を`NOALLOC`にしたことによりスケジューラにより選ばれなくなります。  
(そもそもスタックが解放されているため、プロセスの復帰は不可能です)  
  
また、他のプロセスを終了させる関数はまだ実装されていません。  
現状はFIFOなどを通じて、タスク間での通信を行い、他のタスクを終了させるような仕組みを作る必要があります。  

## マルチタスク機能の有効化
ここまでの説明で解説してきた処理を実際にOSに組み込むことで、マルチタスク機能を有効化します。  
ただプロセスを割り当てるだけでは、まだマルチタスクは起動しません。  
マルチタスクを起動するためには、スケジューラを起動する必要があります。  

```

void test_task(char *str, int interval){
    while(1){
        serial_putstr(str);
        for(int i = 0; i < interval; i++);
    }
}

//OSの初期化処理の中で
{
    //メモリの初期化(GDT, ページング、メモリアロケータ)
    //割り込みの初期化(IDT, PIC)
    //タイマ割り込みの初期化(PIT)
    //シリアル通信の初期化
    //これらの初期化については、wikiのそれぞれのページを参照してください

    //マルチタスク初期化
    init_mtask();

    //新規プロセス作成
    Process *p;
    p = proc_alloc();
    ktask_init(p, "test", (uint32_t)test_task, sizeof(char *) + sizeof(int), "test task\n", 1000000);
    
    p = proc_alloc();
    ktask_init(p, "test2", (uint32_t)test_task, sizeof(char *) + sizeof(int), "test task2\n", 1500000);

    // スケジューラタスクに切り替えて、これ以降はスケジューラによるタスク選択に委ねる
    start_mtask(CPU->sched.sched_proc->context);
}
```

`start_mtask`関数は、スケジューラを起動する関数です。  
この関数は、スケジューラのコンテキストを引数として受け取り、`context_switch`関数を呼び出して、スケジューラのコンテキストに切り替えます。  
中身は、`context_switch`関数の後半部分だけを書いたもので、コンテキストの保存はせずに、引数で受け取ったコンテキストの復元だけを行います。  
```
;void start_mtask(Context *sched_context)
global start_mtask
start_mtask:
    mov eax, [esp + 4]
    mov esp, eax
    
    pop edi
    pop esi
    pop ebx
    pop ebp
    
    ret
```

これ移行、タイマ割り込みが発生すると、割り込みハンドラが実行され、スケジューラが次に実行するタスクを決定し、そのタスクに切り替えることで、マルチタスクが実現されます。  

