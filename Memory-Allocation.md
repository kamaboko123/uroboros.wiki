# Physical Memory
4KBの固定長(ページ単位)で割り当てる。  
メモリを管理するための配列を用意し、1要素を1ページのフラグとして管理する。  
```
memory[0] -> 0x0000 - 0x0fff
memory[1] -> 0x1000 - 0x1fff
memory[2] -> 0x2000 - 0x2fff
...
```
空きメモリの探索は単純なループ。  
解放時は対象の要素のフラグをクリアすればいい。  


# Virtual Memory
K&Rライクなmallocを実装する。  
要求されたメモリを「ブロック」として割り当てる。  
ブロックは、flags(割り当て状況を記録する)、addr(ブロックの開始アドレス)、size(ブロックのサイズ)を基本情報に持つ。  
ブロックの各要素は、addr順に双方向のリスト構造になっている。  
```
|block1 free,  addr:0x0000, size:0x100|
|block2 alloc, addr:0x0100, size:0x200|
|block3 free,  addr:0x0300, size:0x700|
```


