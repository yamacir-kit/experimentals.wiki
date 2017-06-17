### ウィンドウの表示

`XCreateWindow`で作るだけではダメ  
`XMap`ないしは`XMapRaised`でマップして，それだけでもダメなのが面倒くせえところ  
`XFlush`でこれを押し込まないと表示までいかない  

面倒なら`XSynchronize`を`true`にしておくこと