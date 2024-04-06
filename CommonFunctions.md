このwiki内でよく使う関数をここに記載します。(個別の記事内に書いてしまうと、重複する内容が多くなってしまうため)  
in, out, lgdt, lidt命令などの、コンパイラが生成しない命令をアセンブラで記述してCから呼び出せるようにしていたり、strlenやstrncpyのような汎用的な処理を提供する関数が該当します。

WIP


## グローバル変数
システム全体で共有する変数です。  
現在は以下のように１つの構造体にまとめています。

```
typedef struct SYSTEM{
    //コンソール(Serial port)
    Queue8 *com1_in;
    Queue8 *com1_out;
    //タスクスイッチ用タイマ
    Queue8 *task_timer;
    
    //Console
    Console *console1;

    //タイマ管理
    TIMERCTL *timerctl;

    //CPU構造体(multitask)
    Cpu *cpu;

    uint8_t *vram;
} SYSTEM;
```

また、この変数の領域はOS起動時に、仮想メモリのセットアップが完了したあとにvmallocにより確保されます。  
```
extern SYSTEM *sys;

sys = (SYSTEM *)kvmalloc(sizeof(SYSTEM));
//このあと各機能の初期化時に、各メンバが初期化される
```
