さて、この関数の第一引数にthisがあるわけですが、これを使ってsubgunの段数を取得して出力するコードが以下です。
ポインタとかキャストが乱用されてるので、見直せるように整理したいと思います。
```cpp
char __fastcall hShoot(int *this1, void* edx, int a2, int a3, int a4)
{
    std::cout << *(int*)(*(uintptr_t*)((uintptr_t)this1 + 0x14)) << std::endl;
    return oShoot(this1, a2, a3, a4);
}
```

これはsubgunクラスの様子です。subgunクラスのベースアドレス+0x14先のポインタの指すアドレスに弾の値が保存されています。

![overview](https://user-images.githubusercontent.com/33578715/95542786-515e3f00-0a29-11eb-9320-00429a7e7701.png)

まず、`this1`にはクラスのベースのアドレスが保存されています。画像でいう0xD7AAD8です。

ただ`this1`はそのままでは`int*`型なので、`uintptr_t`型に変換しないと`+0x14`とした時の計算結果がうまくいきません。なので`(uintptr_t)this1 + 0x14`となっています。

そして、アドレス`0xD7AAEC`は`0xD7A690`を指すポインタです。

まず、`((uintptr_t)this1 + 0x14)`単体ではアドレスなどではなくただの数字なので、これがアドレスということをコード内で定義する必要があります。

```cpp
(uintptr_t*)((uintptr_t)this1 + 0x14)
```
とすることで、 **「`0x00E3AAEC`は`uintptr_t`型の値を格納するアドレスだよ」** ということを定義しています。
ただアドレスということを定義しているだけなので値が変わったりはしません。

そして
```cpp
*(uintptr_t*)((uintptr_t)this1 + 0x14)
```
のようにデリファレンスすることで、`0xE3A690`という値を取得しています。

次に
```cpp
(int*)(*(uintptr_t*)((uintptr_t)this1 + 0x14))
```
とすることで**0xE3A690**は **「int型の値を格納するアドレスです」** ということを定義しています。

最後に
```cpp
*(int*)(*(uintptr_t*)((uintptr_t)this1 + 0x14))
```
のようにデリファレンスすることで、29という値を取得しているというわけです。

