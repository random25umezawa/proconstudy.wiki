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

## 数字の入出力

```c
int      a;
long int b;
float    c;
double   d;
scanf("%d%ld%f%lf",&a,&b,&c,&d);
printf("%d);
```

## 文字列

```c
char str[1000];
scanf("%s",str);
```