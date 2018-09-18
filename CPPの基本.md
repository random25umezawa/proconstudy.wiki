# 概要

# 名前空間とstd

# stl

# 参照

```cpp
// 引数が参照(&付きのこと)なので、main内から渡された配列そのものを書き換えられる(コピーを渡されるわけではない)
void calc(vector<int> &arr) {
  for(int i = 0; i < arr.size(); i++) {
    arr[i] += 25;
  }
}

int main() {
  vector arr;
  for(int i = 0; i < 25; i++) {
    arr.push_back(i);
  }

  // 呼び出し前、後で値が変わる。引数に%,*,&などを付ける必要は無い
  calc(arr);

  return 0;
}
```