# Initial
* n = [fileSize]
* b = [blockSize] // default: 200 * 1024
* np = n < 3? 3: n + ((n + 1) % 2)
* while ([fileSize] < np) file zerofill

# Data Block
```file
[block size]|[file size]|[slice number]|[method]|[file id]\r\n[file body]
```
```file
200|13283|1|2x|a1b2c3d4
ooxxooxxooxxooxoxxxoxxx
```