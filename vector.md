# 概要

**vector**は可変長配列です。

以下のようにして使います。
```cpp
#include <iostream>
#include <vector>

using namespace std;

int main() {
  int n;
  cin >> n;

  // 大きさ0のvectorを用意
  vector<int> arr;

  for(int i = 0; i < n; i++) {
    int a;
    cin >> a;
    // 要素を末尾に追加
    arr.push_back(a);
  }

  // 要素数取得
  int center = arr.size()/2;

  // 要素アクセス
  cout << arr[center] << endl;

  return 0;
}
```

# 利点

* サイズを指定しなくてもいい
* 値のアクセス方法が通常の配列と同じ
* stlの関数が使える(sort,lower_boundなど)
* いろいろ

# 各種関数

## コンストラクタ
`vector<string> arr;  // 大きさ0の配列`

`vector<bool> arr(10,true);  // 大きさ10の配列で全要素true`

## 要素追加
`arr.push_back(hoge)`

## 要素数取得
`int hoge = arr.size()`

# 参考プログラム

## 10000までの素数を出力する
```cpp
#include <iostream>
#include <vector>

using namespace std;

int main() {
  vector<int> p;

  for(int i = 2; i <= 10000; i++) {  // 素数候補i
    bool flag = true;  //割り切れるフラグ
    for(int j = 0; j < p.size(); j++) {
      int _p = p[j];  // 既に求まっている素数
      if(i<_p*_p) break;  // √i以降は考慮する必要が無い
      if(i%_p==0) flag = false;  // 素数で割り切れたら駄目
      if(!flag) break;
    }
    if(flag) p.push_back(i);  // 割り切れるフラグが折れてなければ追加
  }

  for(int i = 0; i < p.size(); i++) cout << p[i] << endl;

  return 0;
}
```

通常の配列を使って素数の追加をしていくには、配列自体\+今何個格納されているかを表す数字が必要。  
想定以上に要素数があった場合には配列を拡張しなければならない。

この辺りを良い感じにやってくれる。

# 参考問題

# 参考ページ
C++日本語リファレンス https://cpprefjp.github.io/reference/vector.html  
C++ 動的配列クラス std::vector 入門 http://vivi.dyndns.org/tech/cpp/vector.html