# Initial
* n = [fileSize]
* b = [blockSize] // default: 200 * 1024
* np = n < 3? 3: n + ((n + 1) % 2)
* while ([fileSize] < np) file zerofill

# Data Block
```file
[## 1 ##][## 2 ##][## 3 ##][## 4 ##][## 5 ##][## 6 ##]
```
- Shard Body: 1 ~ N Bytes
- Slice Order: 4 Bytes
- Slice Count: 4 Bytes
- Cost: 1 Byte || 0 Byte
- Owner: 8 Bytes || 0 Byte
- Hashcash: M Bytes || 0 Byte