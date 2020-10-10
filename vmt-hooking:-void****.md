# ざっくり概要
MSDetourの`DetourFunction()`の第一引数には、フック対象のvirtual関数の先頭アドレスを渡さなければいけないのですが、その際`void*`をうまく使うことでコード量を大幅に減らせることがわかりました。でもこれはどういうことなのかパッと見よくわからないので、それについて解説を残そうと思います。

まず以下はコードの全体です。

```cpp
void*** pSubgunVtable = *reinterpret_cast<void****>(*reinterpret_cast<uintptr_t*>(Modulebase + baseOffset) + subgunOffset);
oShoot = reinterpret_cast<tShoot>(DetourFunction(reinterpret_cast<PBYTE>((*pSubgunVtable)[4]), reinterpret_cast<PBYTE>(hShoot)));
```

以下の画像の紫のラインのポインタが指す値(`0x00463810`)が`DetourFunction()`の第一引数に渡す値です。(つまりvirtual関数の先頭アドレス)
このページでは「なぜ`(*pSubgunVtable)[4]`の値が`0x00463810`になるのか」という部分の解明を目的とした解説をします。

![memoryView1](https://user-images.githubusercontent.com/33578715/95649996-5d263000-0b13-11eb-9bca-6f7115c26f99.png)

# 本題

1行目の段階でとあるメモリアドレスを`void***`型に変換して`pSubgunVtable`という変数に代入しています。

```cpp
void*** pSubgunVtable = *reinterpret_cast<void****>(*reinterpret_cast<uintptr_t*>(Modulebase + baseOffset) + subgunOffset);
```

そして`pSubgunVtable`を出力してみると、`0x00EBAAD8`が入っていることがわかりました。(下画像の紫ラインですね)

![memoryView2](https://user-images.githubusercontent.com/33578715/95650148-3b797880-0b14-11eb-9ba9-56458aa5a043.png)

---

試しに`*pSubgunVtable`の中身を出力してみると、`0x004EA65C`が出力されます。
`0x004EA65C`をメモリビューで見てみると、SubgunクラスのV-table配列の1つ目のvirtual関数のアドレスであることがわかります。(下画像の紫のライン)

`*pSubgunVtable`は`pSubgunVtable`を一度デリファレンスしているため、`void**`型になります。

V-tableというのはそもそも、**各virtual関数ポインタの配列**ですので、`void**`とは「"ポインタの配列"の先頭アドレス」を表すということがわかります。
二つある`*`のうち一つは配列の意味を表すんですね。

![vtableArray](https://user-images.githubusercontent.com/33578715/95651885-d0ce3a00-0b1f-11eb-8f2b-a4bb3c83bc4f.png)

---

さて、最後に`(*pSubgunVtable)[4]`の意味について解説します。
分かりやすいように少し分解したコードを載せておきます。

以下の`ps4`が`(*pSubgunVtable)[4]`と同義です

```cpp
void** ps = *pSubgunVtable; //0x004EA65C
void* ps4 = ps[4] //0x463810
```

この時psは「vtable配列の先頭のアドレス」を指します。

そして、この場合`ps[n]`はps配列のn番目の**値**を取り出す行為なので、`ps[4]`とすると5番目のアドレスに格納されている**値**である`0x463810`が取り出されます。

`0x463810`というのは関数が格納されているアドレスなのでvoid*型とすることができるってわけですね。

そういうわけで、`(*pSubgunVtable)[4]`には5番目のvirtual関数のアドレスが格納されているため`DetourFunction`に渡せるというわけですね


# 余談: void* とは

`void*`型についてこんがらがった時のために、自分の考える「`void*`型とは何か」を書いておきます。

`void*`型は、何らかの値のアドレスを保持するための型です。むしろアドレスしか保持できません。
例えば`int*`型は、「"intの値を持つアドレス"を値として持っているアドレス」という意味ですが、`void*`は単純に「何かしらの値のアドレス」という意味です。

`void*`型自体はサイズが決まっていないため、それが何の値を示すのかを定義するには先にサイズが決まっている型のポインタにキャストする必要があるんですね。

これはサンプルコードです。

```cpp
uintptr_t num = 56789;
void* numVoid = &num;

std::cout << numVoid << std::endl;               // 012FFE80
std::cout << (uintptr_t*)numVoid << std::endl;   // 012FFE80
std::cout << *(uintptr_t*)numVoid << std::endl;  // 56789
```

まず`numVoid`の出力結果は56789が保存されているアドレスでした。
また、`(uintptr_t*)numVoid`も当たり前ですがアドレスでした。
`numVoid`自体をデリファレンスすることはできません。サイズがわからないからです。
ただ、`*(uintptr_t*)numVoid`とすると、サイズが4バイトということが確定するため56789という値を取り出すことができました。