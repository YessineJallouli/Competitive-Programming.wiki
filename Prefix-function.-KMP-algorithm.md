Let's begin with prefix function : 
```Cpp
vector<int> prefix_function(string &s) {
   int n = s.size();
   vector<int> pr(n);
   pr[0] = 0;
   for (int i = 1; i < n; i++) {
      int j = pr[i-1];
      while (j > 0 && s[j] != s[i])
         j = pr[j-1];
      if (s[i] == s[j])
         j++;
      pr[i] = j;
   }
   return pr;
}
```
Resources : \
https://www.youtube.com/watch?v=GTJr8OvyEVQ \
https://www.youtube.com/watch?v=KG44VoDtsAA \
https://cp-algorithms.com/string/prefix-function.html \
