# UroborOS
UroborOS projectへようこそ。  
UroborOSは、趣味のお勉強のために開発しているx86向けのオペレーティングシステムです。  
このWikiはUroborosの実装メモです。  
OSを実装するために必要なx86(主に32bit)のアーキテクチャのメモを含みます。  
ただし、ここの記載内容が正しいとは限りませんし、アイデアメモ程度で実装がない内容も含みます。  
  
記載されている内容は誤りを大量に含んでいる可能性があります。  
Twitter: @kamaboko123宛にご連絡頂けますと訂正するかもしれません。
  
各ページはできる限り独立して読めるようにしていますが、別ページの記載事項を前提としている場合があります。  
特に[Common Functions and Variables](https://github.com/kamaboko123/uroboros/wiki/Common-Functions-and-Variables)のページは、UroborOSの実装において共通で使用する関数や変数について記載しており、wikiの各ページはこれらの関数や変数を使用していることが多いです。  
上記のページの関数や変数は特に説明していない場合も多いので、まずはこちらのページに目を通しておくことをおすすめします。  

## 参考文献
[OSDev.org](https://wiki.osdev.org/Main_Page)  
[０から作るソフトウェア開発](http://softwaretechnique.web.fc2.com/index.html)  
  
IA-32 インテル® アーキテクチャ ソフトウェア・デベロッパーズ・マニュアル  
[上巻：基本アーキテクチャ](https://www.intel.co.jp/content/dam/www/public/ijkk/jp/ja/documents/developer/IA32_Arh_Dev_Man_Vol1_Online_i.pdf)  
[中巻 A： 命令セット・リファレンス A-M](https://www.intel.co.jp/content/dam/www/public/ijkk/jp/ja/documents/developer/IA32_Arh_Dev_Man_Vol2A_i.pdf)  
[中巻 B： 命令セット・リファレンス N-Z](https://www.intel.co.jp/content/dam/www/public/ijkk/jp/ja/documents/developer/IA32_Arh_Dev_Man_Vol2B_i.pdf)  
[下巻： システム・プログラミング・ガイド](https://www.intel.co.jp/content/dam/www/public/ijkk/jp/ja/documents/developer/IA32_Arh_Dev_Man_Vol3_i.pdf)  
