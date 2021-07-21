```Cpp
void suffix_array(string &s) {
   
   s+= '$';
 
   /// Let's use three vectors :
   /// a contains as left part the pair of two equivalence classes and as the second part the index
   /// p contains the ordering of the strings
   /// c contains the equivalence classes
   
   int n = s.size();
   vector<int> p(n), c(n);
   {
      vector<pair<char,int>> a(n);
      for (int i = 0; i < n; i++) {
         a[i] = {s[i], i};
      }
      sort(a.begin(), a.end());
      for (int i = 0; i < n; i++)
         p[i] = a[i].second;
 
      c[p[0]] = 0;
      for (int i = 1; i < n; i++) {
         c[p[i]] = c[p[i-1]];
         if (a[i].first != a[i-1].first)
            c[p[i]]++;
      }
   }
 
   int k = 0;
   while ((1 << k) < n) {
      vector<pair<pair<int,int>, int>> a(n);
      for (int i = 0; i < n; i++) {
         a[i] = {{c[i], c[(i+(1<<k))%n]}, i};
      }
      sort(a.begin(), a.end());
      for (int i = 0; i < n; i++)
         p[i] = a[i].second;
      c[p[0]] = 0;
      for (int i = 1; i < n; i++) {
         c[p[i]] = c[p[i-1]];
         if (a[i].first != a[i-1].first)
            c[p[i]]++;
      }
      k++;
   }
   for (int i : p)
      cout << i << ' ';
}
```
<img src="https://latex.codecogs.com/svg.image?Complexity&space;:&space;O(n\cdot&space;log^{2}n)" title="Complexity : O(n\cdot log^{2}n)" />


Resources :
Codeforces EDU