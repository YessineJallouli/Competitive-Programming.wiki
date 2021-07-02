```Cpp
int Find(int node) {
   if (par[node] == node)
      return node;
   return Find(par[node]);
}

bool Union(int n1, int n2) {
   int a1 = Find(n1);
   int a2 = Find(n2);
   if (a1 == a2)
      return false;
   par[a1] = a2;
   taille[a2]+= taille[a1];
   maxi = max(maxi, taille[a2]);
   return true;
}