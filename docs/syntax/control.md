# 制御構文
## 反復
```lig
loop x < 100
    print(x)
    x += 1
```
loopは真偽値のみ受け取ります。

## 条件分岐
```lig
if x < 0
    print("負の値")
elif x == 0
    print("ゼロ")
else x > 0
    print("正の値")
```
ifは真偽値のみ受け取ります。

## 巡回
```lig
for a in [1 .. 10]
    print(a)
```
inはベクトルまたはそれを指すポインタのみ受け取ります。