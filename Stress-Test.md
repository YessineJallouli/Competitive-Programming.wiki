### Permission issue
Use ```chmod +x``` followed by file name to get permission.

### Compile with terminal
```sh
g++ gen.cpp -o gen
g++ main.cpp -o main
g++ correct.cpp -o correct 
```

### Create shell script
```Sh
for ((i = 1; i; i++)) do
   echo $i
   ./gen > int
   ./main < int > out1
   ./correct < int > out2
   diff -w out1 out2 || break
done
```
### Execute shell script
```sh
./script.sh
``` 