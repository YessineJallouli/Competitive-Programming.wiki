```Cpp
#include <bits/stdc++.h>
#define ll long long
#define SaveTime ios_base::sync_with_stdio(false), cin.tie(0);
using namespace std;

const int N = 107; // number of nodes
const int M = 1e4+7; // number of edges 
const ll inf = 1e18;

vector<int> pr(N);
vector<ll> d(N);

struct e {
   int a,b,w;
   e() {
      a = b = w = 0;
   }
   e(int _a, int _b, int _w) {
      a = _a;
      b = _b;
      w = _w;
   }
};

vector<e> edge(M);

int n,m;

int main() {
   SaveTime
   cin >> n >> m;
   for (int i = 0; i < m; i++) {
      int a,b,w; cin >> a >> b >> w;
      edge[i] = e(a,b,w);
   }
   d.assign(N, inf);
   pr.assign(N, -1);
   d[1] = 0;
   for (int i = 0; i < n; i++) {
      for (int j = 0; j < m; j++) {
         int a = edge[j].a, b = edge[j].b, w = edge[j].w;
         if (d[a] < inf && d[a] + w < d[b]) {
            d[b] = d[a] + w;
            pr[b] = a;
         }
      }
   }
   // Check negative cycle
   bool negCycle = false;
   for (int i = 0; i < m; i++) {
      int a = edge[i].a, b = edge[i].b, w = edge[i].w;
      if (d[a] + w < d[b]) {
         negCycle = true;
      }
   }
}
```
Resources : \
https://youtu.be/Pn7rCyqwZbQ