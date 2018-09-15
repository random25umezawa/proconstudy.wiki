# Cの場合

## 概要

* stdio.hが要る
* 入力はscanf
* 出力はprintf

```c
import <stdio.h>

int main() {
  int a;
  scanf("%d",&a);
  printf("%d\n",a);
  return 0;
}
```

## scanfとprintf

scanfとprintfは第一引数にフォーマット指定用の文字列、第二引数以降にフォーマット指定子(%d,%sなど)の数の変数を与えます。

フォーマット指定子一覧 - https://www.k-cube.co.jp/wakaba/server/format.html
  
scanfではポインタ、printfでは実体を引数で渡します。


scanfで半角スペースor改行区切りの文字列を一つずつ処理していきます。

例)

input
```
5 moziretu 25
nanntoka 125 cgenngo
```
program
```c
for(int i = 0; i < 3; i++) {
  int a;
  char str[100];
  scanf("%d%s",&a,str);
  printf("%d %s\n", a, str);
}
```
output
```
5 moziretu
25 nanntoka
125 cgenngo
```

## 改行文字の出力

**※プロコンでは出力の最後に改行が必要です。**

改行などの特殊な文字を文字列に含めるために、「エスケープシーケンス」と呼ばれる書き方をします。

'\\'+特定の半角一文字 の形式で表します。

特殊文字(エスケープシーケンス) - 文字と数値 - C言語 入門 - CppDrive - http://www.cppdrive.jp/cstart/num/index5.html

例)
```c
printf("YATTA!\n");
```

## 数字の入出力

```c
int      a;
long int b;
float    c;
double   d;
scanf("%d%ld%f%lf", &a, &b, &c, &d);
printf("%d %ld %f %lf\n", a, b, c, d);
```

long intやdoubleなどは内部的にデータサイズが大きいため、明示的にl付きにしないと正しく表示されません。

## 文字列の入出力

```c
char str[1000];
scanf("%s",str);
printf("%s\n",str);
```

入力のサイズを超えない長さの配列を事前に確保しておく必要があります(1000文字入力されるなら終端文字を考慮して長さ1001以上)。

配列はポインタなので、scanfの第二引数以降で渡す際に&をつける必要はありません。

## 桁揃え

フォーマット指定子一覧 - https://www.k-cube.co.jp/wakaba/server/format.html

## 2次元文字列での入力

***
***
***
***
***


# C\+\+の場合

## 概要

* 入力はcin
* 出力はcout
* <<と>>を使って繋げる
* 型を明示しなくて良い
* ポインタじゃなくて良い
* 名前空間stdに所属

```cpp
import <iostream>

using namespace std;

int main() {
  int a;
  cin >> a;
  cout << a << endl;
  return 0;
}
```

## std

名前空間というものの中でメジャーなやつ。  
c\+\+でコードを書くときに使う基本の関数は大抵この中にある。

`using namespace std;`を使わない場合は、stdに所属する変数や関数を参照するときに毎回`std::`を付ける必要がある。

```cpp
// using namespace std; しない場合
int a;
std::cin >> a;
std::cout << a << std::endl;
```

## cin,cout,endl

cin,coutはそれぞれ、型を自動で判別して入力,出力してくれる。  

cinは入力したい変数を>>で繋いで記述し、  
coutは出力したい変数を<<で繋いで記述する。

どちらもポインタで指定する必要はない。

```cpp
#include <iostream>
#include <string>

using namespace std;

int main() {
  int      a;
  long int b;
  float    c;
  double   d;
  string   s;
  cin >> a >> b >> c >> d >> s;
  cout << a << "," << b << "," << c << "," << d << "," << e << endl;
  return 0;
```

endlは改行文字。

## 桁揃えやフォーマット

iostreamでやるのはめんどくさいのでprintfでやったほうが良い。