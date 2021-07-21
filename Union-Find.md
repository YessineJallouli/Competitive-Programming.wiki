```Cpp
int Find(int node) {
   if (par[node] == node)
      return node;
   return par[node] = Find(par[node]);
}

void  Union(int n1, int n2) {
   int a1 = Find(n1);
   int a2 = Find(n2);
   if (a1 == a2)
      return;
   par[a1] = a2;
   taille[a2]+= taille[a1];
}
```
Resources : 
http://www.france-ioi.org/algo/task.php?idChapter=540&idTask=836