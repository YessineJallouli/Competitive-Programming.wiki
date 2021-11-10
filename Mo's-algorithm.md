```Cpp
#include <bits/stdc++.h>
#define ll long long
#define SaveTime ios_base::sync_with_stdio(false), cin.tie(0);
using namespace std;

const int N = 1e5+7;
int a[N];

struct node {
   int l,r,id;
   node() {
      l = r = id = 0;
   }
   node(int _l, int _r, int _id) {
      l = _l; r = _r; id = _id;
   }
};

int block; // block = sqrt(n)

bool cmp(node n1, node n2) {
   if (n1.l/block < n2.l/block)
      return true;
   if (n1.l/block == n2.l/block && n1.r < n2.r)
      return true;
   return false;
}

int main() {
   SaveTime
   int n; cin >> n;
   block = sqrt(n);
}
```
Resources : \
https://cp-algorithms.com/data_structures/sqrt_decomposition.html \
Problems : \
https://vjudge.net/problem/CodeChef-IITI15