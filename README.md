# DIY PCE Card

## Overview

PCE用のメモリカード（4Mbit）とライターの自作です。

## Files

・pce_card1.comp : CADデータ(CADLUS X).

・pce_wr.comp : ライターのCADデータ(CADLUS X).

・wr.prg : ライターのプログラム(Pi STARTER版).Raspberry Pi4以降で動作不可能なので注意。

・wr_fc.py : ライターのプログラム(Python版).FC/GB/PCE共通です。

https://github.com/nicotakuya/diyfccartridge/blob/main/wr_fc.py

## Parts
メモリカード用部品

・(U1) 4Mbit フラッシュメモリ SST39SF040-70-4C-PHE

ライター用部品

・(U1/U2)I/Oエキスパンダ https://akizukidenshi.com/catalog/g/gI-10644/

・(U3)三端子レギュレータ48M05 https://akizukidenshi.com/catalog/g/gI-00451/

・(U4)74HC32 ロジックIC	  https://akizukidenshi.com/catalog/g/gI-12877/

・(D1/D2)ダイオード	 

・(LED1/2/3)LED	 

・(CN1)PCエンジン(HuCard)用のコネクタ。入手が難しいです。	 

・(CN2)2x20pinピンヘッダ	 

・(R1/2/3/4)抵抗

## プリント基板

メモリカード

・基板は板厚1.6mmで製造して、約0.4mmの厚紙を足しました。最初から2mmで製造する方法もあります。

・端子部分にはハンダレベラー処理を推奨します。

![pce_card](https://user-images.githubusercontent.com/5597377/131228920-34a01e38-0645-4db0-aa4e-b4ba0f52f619.png)

ライター

![pce_wr](https://user-images.githubusercontent.com/5597377/131228988-7d922856-d1d2-4879-8a75-f74ee6f65cd5.png)

## movie

https://www.youtube.com/watch?v=CV6kTOanBV0
