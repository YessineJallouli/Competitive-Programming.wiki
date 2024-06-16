Generate Euler function :
```Cpp

#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int N = 1e5+7;

int main() {
    for (int i = 0; i < N; i++)
        phi[i] = i;
    for (int i = 1; i <= n; i++) {
        for (int j = 2 * i; j <= n; j += i) {
            phi[j] -= phi[i];
        }
    }
}

```