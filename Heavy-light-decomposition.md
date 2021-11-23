```Cpp
#include <bits/stdc++.h>
#define ll long long
#define SaveTime ios_base::sync_with_stdio(false), cin.tie(0);
using namespace std;

const int N = 1e5+7;
int sz[N];
int heavy[N];
int segTree[4*N];
int color[N];
vector<vector<pair<int,int>>> tree(N);
vector<int> segment_ids;
int segmentPos[N];
int n;

void dfs1(int node, int pr = -1) {
    sz[node] = 1;
    int mx = 0;
    for (auto [ch,w] : tree[node]) {
        if (ch == pr)
            continue;
        dfs1(ch, node);
        sz[node]+= sz[ch];
        if (mx < sz[ch]) {
            mx = sz[ch];
            heavy[node] = ch;
        }
    }
}

void dfs2(int node, int pr = -1) {
    segment_ids.push_back(node);
    segmentPos[node] = segment_ids.size()-1;
    if (heavy[node])
        dfs2(heavy[node], node);
    for (auto [ch, w] : tree[node]) {
        if (ch == pr || ch == heavy[node])
            continue;
        dfs2(ch, node);
    }
}

int mrg(int a, int b) {
    return max(a,b);
}

void build(int id = 0, int ns = 0, int ne = n-1) {
    if (ns == ne) {
        segTree[id] = color[ns];
        return;
    }
    int md = (ns+ne)/2;
    int l = 2*id+1;
    int r = 2*id+2;
    build(l,ns,md);
    build(r,md+1,ne),
    segTree[id] = mrg(segTree[l], segTree[r]);
}

void upd(int pos, int val, int id = 0, int ns = 0, int ne = n-1) {
    if (pos < ns || pos > ne)
        return;
    if (ns == ne) {
        segTree[id] = color[segmentPos[ns]];
        return;
    }
    int md = (ns+ne)/2;
    int l = 2*id+1;
    int r = 2*id+2;
    upd(pos, val, l, ns, md);
    upd(pos, val, r, md+1, ne);
    segTree[id] = mrg(segTree[l], segTree[r]);
}

int neutral = 0;

int get(int qs, int qe, int id = 0, int ns = 0, int ne = n-1) {
    if (qs > ne || qe < ns)
        return neutral;
    if (ns >= qs && ne <= qe)
        return segTree[id];
    int md = (ns+ne)/2;
    int l = 2*id+1;
    int r = 2*id+2;
    int n1 = get(qs, qe, l, ns, md);
    int n2 = get(qs, qe, r, md+1, ne);
    return mrg(n1,n2);
}

int main() {
    //SaveTime;
    int T; cin >> T;
    while (T--) {
        segment_ids.clear();
        cin >> n;
        for (int i = 0; i < n-1; i++) {
            upd(i+1, 0);
            int a,b,w; cin >> a >> b >> w;
            tree[a].push_back({b,w});
            tree[b].push_back({a,w});
        }
        dfs1(1);
        dfs2(1);
        build();
    }
}
```