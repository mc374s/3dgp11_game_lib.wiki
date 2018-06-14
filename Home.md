Welcome to the 3dgp11_game_engine wiki!

キー入力の例<br>
`スペース`キーを押している時
```
if(KEY_BOARD.Space){
    funcDoSomething();
}
```
`C`キーを離した時
```
if(KEY_TRACKER.released.C){
    funcDoAnotherthing();
}
```

コントローラー入力の例<br>
`X`ボタンを押している時
```
if(GAME_PAD.buttons.a){
    funcDoSomething();
}
```
`X`ボタンを離した時
```
if(PAD_TRACKER.x == PAD_TRACKER.PRESSED){
    funcDoAnotherthing();
}
```