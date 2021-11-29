```Cpp
#include <bits/stdc++.h>
#define ll long long
#define SaveTime ios_base::sync_with_stdio(false), cin.tie(0);
using namespace std;

const int N = 1e5+7;
int sz[N], heavy[N], depth[N], top[N], pos[N], par[N];
vector<vector<int>> tree(N);
vector<int> segment_ids;
int n;

void dfs(int node, int pr = -1) {
    sz[node] = 1;
    int mx = 0;
    for (int ch : tree[node]) {
        if (ch == pr)
            continue;
        par[ch] = node;
        depth[ch] = depth[node] + 1;
        dfs(ch, node);
        sz[node]+= sz[ch];
        if (mx < sz[ch]) {
            mx = sz[ch];
            heavy[node] = ch;
        }
    }
}

void decompose(int node, int head, int pr = -1) {
    segment_ids.push_back(node);
    pos[node] = segment_ids.size()-1;
    top[node] = head;
    if (heavy[node]) {
        decompose(heavy[node], head, node);
    }
    for (int ch : tree[node]) {
        if (ch == pr || ch == heavy[node])
            continue;
        decompose(ch, ch, node);
    }
}

int main() {
    //SaveTime;
    cin >> n;
    for (int i = 1; i <= n; i++) {
        int nb; cin >> nb;
        for (int j = 0; j < nb; j++) {
            int v; cin >> v;
            tree[i].push_back(v);
            tree[v].push_back(i);
        }
    }
    depth[1] = 0;
    par[1] = 1;
    dfs(1);
    decompose(1, 1);
    int q; cin >> q;
    while (q--) {
        int a,b; cin >> a >> b;
        for (; top[a] != top[b]; b = par[top[b]]) {
            if (depth[top[a]] > depth[top[b]])
                swap(a,b);
            // query : pos[top[b]] .. pos[b]
        }
        if (depth[a] > depth[b])
            swap(a,b);
        // query : pos[a] .. pos[b]
        cout << a << '\n';
    }
}
```