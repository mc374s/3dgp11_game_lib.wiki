Welcome to the 3dgp11_game_engine wiki!

キー入力の例<br>
`スペース`キーを押してる
```
if(KEY_BOARD.Space){
    funcDoSomething();
}
```
`C`キーを離した
```
//　#define KEY_UP(vk_code) ((GetAsyncKeyState(vk_code) & 0x8000 ? 0 : 1))
if(KEY_UP('Z')){
    funcDoAnotherthing();
}
```