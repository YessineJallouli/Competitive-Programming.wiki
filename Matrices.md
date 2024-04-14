```Cpp
// this is a structure for a square matrix 

struct matrix {
    int mod = 1e9+7;
    vector<vector<int>> values;
    explicit matrix(int n) {
        values.resize(n, vector<int>(n, 0));
    }
    static matrix identity(int n) {
        matrix res(n);
        for (int i = 0; i < n; i++)
            res.values[i][i] = 1;
        return res;
    }
    matrix operator*(const matrix& A) const {
        int n = (int) values.size();
        matrix res(n);
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                ll sum = 0;
                for (int k = 0; k < n; k++) {
                    sum = (1LL*sum + (1LL*values[i][k]*A.values[k][j])%mod)%mod;
                }
                res.values[i][j] = (int) sum;
            }
        }
        return res;
    }

    matrix& operator=(const matrix& A) {
        int n = (int) values.size();
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                values[i][j] = A.values[i][j];
        return *this;
    }

    void print() {
        int n = (int) values.size();
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                cout << values[i][j] << ' ';
            }
            cout << '\n';
        }
    }
};

matrix fastP(matrix &a, ll pw) {
    int n = (int) a.values.size();
    matrix ans = matrix::identity(n);
    while (pw > 0) {
        if (pw & 1)
            ans = ans*a;
        a = a*a;
        pw/=2;
    }
    return ans;
}

```
Problems : \
https://codeforces.com/contest/821/problem/E \
https://cses.fi/problemset/task/1096