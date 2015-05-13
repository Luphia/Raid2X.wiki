# Initial
* sliceSize = 200 * 1024
* n = [fileSize]
* np = n < 3? 3: n + ((n + 1) % 2)
* while ([fileSize] < np) file zerofill
