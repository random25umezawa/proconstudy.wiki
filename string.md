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
`string str;  // 長さ0の文字列`

## 演算子
```cpp
// 代入
str = "hello";
// 連結
str += "world";
// インデックス要素
cout << str[5] << endl;
```

# 参考ページ
C++日本語リファレンス https://cpprefjp.github.io/reference/string/basic_string.html  
C++ 動的配列クラス std::vector 入門 http://vivi.dyndns.org/tech/cpp/string.html