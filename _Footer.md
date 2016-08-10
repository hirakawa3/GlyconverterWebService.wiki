#GlyConvert Webservice wiki

##overview
>URLエンコーディングされた糖鎖配列形式を変換し、ブラウザに出力するWebサービス(現在は非公開）
>> *利用可能な変換経路*
>>* GlycoCTtoWURCS WURCStoIUPAc

##Parameter
>* 入力時、①変換したい糖鎖配列(fromseq)　②入力形式(fromseqformat)　④出力形式(toseqformat) ➂出力文書形式(type)　を指定する。
>* fromseqとtoseqformatは大文字
>* 入力書式の例（WURCS -> IUPAC)
>* `http://192.168.11.5:8082/convert?fromseq=WURCS%3d2%2e0%2f2%2c2%2c1%2f%5bha122h-2b_2-5%5d%5ba2122h-1a_1-5%5d%2f1-2%2fa2-b1&toseqformat=IUPAC&fromseqformat=WURCS&type=text
`

