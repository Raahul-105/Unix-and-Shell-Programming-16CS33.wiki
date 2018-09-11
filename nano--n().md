**Explanation:** When compressing, do not save the original file name and timestamp by default. (The original name is always saved if the name had to be truncated.) When decompressing, do not restore the original file name if present (remove only the gzip suffix from the compressed file name) and do not restore the original timestamp if present (copy it from the compressed file). This option is the default when decompressing.

We are compressing "abcdef.jpg" by using "n" option

**Command to be written:** gzip -n abcdef.jpg