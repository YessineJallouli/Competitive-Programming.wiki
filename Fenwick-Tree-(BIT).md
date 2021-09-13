Sum of a range + update
```Cpp
#include <bits/stdc++.h>
#define ll long long
#define SaveTime ios_base::sync_with_stdio(false), cin.tie(0);
using namespace std;
const int N = 1e5 + 7;
int tree[N];

// Fenwick tree is used only for sum and xor (I guess)

void upd(int x, int val) {
   for (; x < N; x += x&(-x))
      tree[x]+= val;
}

int get(int x) {
   int res = 0;
   for (; x; x-= x&(-x))
      res+= tree[x];
   return res;
}

int n;
int a[N];

int main() {
   SaveTime
   cin >> n;
}