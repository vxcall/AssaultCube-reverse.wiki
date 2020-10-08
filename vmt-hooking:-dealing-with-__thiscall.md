SubgunクラスのVtableの見た目。
5つめの関数に`SomeThingExecutedWhenYouFire`と名付けた。この関数はsubgunを撃った時に一発につき一回実行される関数。

![subgunVtable](https://user-images.githubusercontent.com/33578715/95460836-07814480-09a8-11eb-9408-3308781e5760.png)

次の画像はIDAでF5押したときに見れる`SomeThingExecutedWhenYouFire`のpseudo codeの中身。
この関数の呼出規約は `__thiscall`、つまりこれはSubgunクラスのメンバ関数。
引数は(int *this, int a2, int a3, int a4)となっている。

![decompiled](https://user-images.githubusercontent.com/33578715/95461123-6b0b7200-09a8-11eb-8a50-b3688e6e839d.png)

呼出規約が`__thiscall`の場合、関数の型はこんな感じになる。

```cpp
using tShoot = char (__thiscall*) (int *this1, int a2, int a3, int a4);
```

少しややこしいのが、実際にフックに使われる関数のコピー。以下のような感じになる。
2つポイントがある。
- `__thiscall`の代わりに`__fastcall`を使う。
- 呼出規約`__fastcall`は第二引数でedxレジスタを受け取らなければならない。なので第二引数を`void* edx`とする

```cpp
char __fastcall hShoot(int *this1, void* edx, int a2, int a3, int a4)
{
    std::cout << "Fired" << std::endl;
    return oShoot(this1, a2, a3, a4); //オリジナルの関数の返り値を返すことによって、問題が起きないようにしている
}
```

このコードは`AssaultCube-reverse/Hook/SubgunShootFunc`にある。
