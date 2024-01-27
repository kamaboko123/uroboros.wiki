# Queue
普通のキューで特筆する点はないが、Uroborosでは頻繁に使うデータ構造なので簡単に説明します。  
キューとは、FIFO(First In, First Out)なデータ構造です。  
FIFOとは、最初に入れたデータは最初に取り出されることを意味します。  
データを一時的にバッファに保存しておき、あとから順番に取り出したい場合に使用されます。  
また、UroborOSにおけるキューはリングバッファとして実装されます。  
  
## UroborOSでのキューの扱い
キューは単純なデータ構造ですが、同時に非常に便利で強力です。  
UroborOSにおいてキューは、あらゆるところで使用されます。  
  
例えば、シリアルポートの入出力です。
シリアルポートからの入力をこれをコマンドラインとつなげる場合を考えます。  
入力内容によっては、コマンドが実行されたり、そのほか時間のかかる処理が発生する可能性があります。  
しかし、割り込み処理は可能な限り短く済ませて、早く次の割り込みを処理可能な状態にするのが望ましいです。  
なぜなら、他の割り込みを受けられない状態が続くということは、応答性の低下を招くからです。  
そこで、割り込み処理と、コマンドライン処理の間にキューをはさみます。  
割り込み処理の中ではシリアルポートの受信をキューに入れるのみとし、コマンドライン処理は割り込みとは独立して行うようにします。  
これにより、割り込み処理は素早く完了させ、次の割り込みを待つことができます。  
  
また、プロセス間の通信を考えてみましょう。  
バッファ（キュー）が存在すれば、データの送信側のプロセスはバッファにデータを書き込むだけでよく、受信側で全データを受信するのを待つ必要はありません。  
送信側はバッファ（キュー）への書き込み後は別の処理ができます。  
受信側は必要なタイミングでバッファ（キュー）からデータを取り出せばよく、キューにデータが入るまでは待っておけばいいだけです。  

このようにキューを使うことで、データの送信側と受信側で処理を非同期に行うことができます。  
これに加えて、あらゆるデータの送受信をキューで行うことにしておけば、各処理のデータフローのインターフェースが統一され、あらゆる入出力処理に互換性を持たせることができるようになります。（送受信する処理を入れ替えることも容易になる）  

## キューの実装

### 構造体
```
typedef struct Queue8{
    uint32_t size;
    uint8_t *buf;
    uint32_t head;
    uint32_t tail;
    uint32_t drop;
    uint8_t default_value;
} Queue8;
```

### 初期化
```
void q8_init(Queue8 *q, uint8_t *buf, uint32_t buf_size, uint8_t default_value){
    q->size = buf_size + 1;
    q->buf = buf;
    q->head = 0;
    q->tail = 0;
    q->drop = 0;
    q->default_value = default_value;
}

Queue8 *q8_make(uint32_t size, uint8_t default_value){
    Queue8 *mem = (Queue8 *)vmalloc(sizeof(Queue8) + sizeof(uint8_t) * size + 1);
    //先頭をキューの管理用、後ろをバッファにする
    q8_init(mem, (uint8_t *)(mem) + sizeof(Queue8), size + 1, default_value);

    memset((char *)mem->buf, 0, size);

    return mem;
}

```

### 入力(enqueue)

```
bool q8_full(Queue8 *q){
    return (q->tail + 1) % q->size == q->head;
}

void q8_in(Queue8 *q, uint8_t data){
    if(q8_full(q)){
        //キューがいっぱい
        q->drop += 1;
        return;
    }
    q->buf[q->tail] = data;
    q->tail++;
    q->tail %= q->size;
}

```

### 出力(dequeue)
```
bool q8_empty(Queue8 *q){
    return q->tail == q->head;
}

uint8_t q8_de(Queue8 *q){
    if(q8_empty(q)){
        return q->default_value;
    }
    uint8_t data = q->buf[q->head];
    q->head++;
    q->head %= q->size;
    return data;
}

```