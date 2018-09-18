# 概要

**string**は文字列を表す型です。

以下のようにして使います。
```cpp
#include <iostream>
#include <string>

using namespace std;

int main() {
  // 長さ指定無しでstringを用意
  string str;
  // cinで入力可能
  cin >> str;

  // 例として、入力文字列から'.'を除いた文字列を作ることを考える
  string ans;

  // 長さはvector等と同様にsize()で取れる
  for(int i = 0; i < str.size(); i++) {
    // 前からi番目のcharはstr[i]で取れる
    if(str[i] != '.') {
      // こっちでもいい
      ans += str.at(i);
    }
  }

  // coutで出力可能
  cout << ans << endl;

  return 0;
}
```

# 利点

* 最大サイズを指定しなくてもいい
* 文字列の長さなども管理してくれている
* \+,=,[]などの演算子が使える
* 関数いろいろ用意されている
* vector等と同様にiterator等も使える

# 各種関数

## コンストラクタ
```cpp
// 長さ0の文字列
string str1;
// 指定文字列で初期化
string str2 = "hoge";
string str3("huga");
```

## 要素数取得
```cpp
// どっちでもOK
int hoge = str.size();
int huga = str.length();
```

## 演算子
```cpp
// 代入
str = "hello";
// 連結
str += "world";
// インデックス要素
cout << str[5] << endl;
```

## 文字列検索
```cpp
string str = "Kittens of a cat, Child of a lion A lion.";
string find_word = "of";

string::size_type pos;
do{
  // find_wordを指定インデックス以降から検索する(文字列全体を検索するなら第二引数は不要)
  pos = str.find(find_word, pos + find_word.length());
  cout << pos << endl;
}while(pos != string::npos);
```

## 文字列切り取り

```cpp
string str = "abcdefg";
// substr(a,b)は a <= i < b になる範囲を取ってくる
string res1 = str.substr(2); // "cdefg"
string res2 = str.substr(2,5); // "cde"
```

## 文字列比較
```
// 後で書く
```
http://judge.u-aizu.ac.jp/onlinejudge/commentary.jsp?id=ITP1_9_C&pattern=pre&type=language&filter=C%2B%2B

## 文字列分割

何故か標準で用意されてないので必要なら自分で用意してください。  
大抵の言語では "apple,banana,cherry".split(",") => {"apple","banana","cherry"} みたいになる関数があります。 
http://vivi.dyndns.org/tech/cpp/string.html#split

# 問題
白昼夢 - https://beta.atcoder.jp/contests/arc065/tasks/arc065_a

# 参考ページ
C++日本語リファレンス https://cpprefjp.github.io/reference/string/basic_string.html  
C++ 動的配列クラス std::vector 入門 http://vivi.dyndns.org/tech/cpp/string.html  
Introduction to Programming I - String - http://judge.u-aizu.ac.jp/onlinejudge/topic.jsp?cid=2#problems/ITP1_9