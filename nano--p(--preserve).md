**Explanation:** Preserve the XON and XOFF sequences (^Q and ^S) so they will be caught by the terminal.

**Command to be written:** nano -p hi

**Snap:**

`After entering the command`

![](https://github.com/Raahul-105/Unix-and-Shell-Programming-16CS33/blob/master/ant-p01.PNG?raw=true)

`After using ^S command,the data being sent to the editor will be stopped i.e the data is preserved,but not visible`

![](https://github.com/Raahul-105/Unix-and-Shell-Programming-16CS33/blob/master/ant-p02.PNG?raw=true)

`After using ^Q command,the data which is stopped(preserved) will be started and will be visible on the editor`

![](https://github.com/Raahul-105/Unix-and-Shell-Programming-16CS33/blob/master/ant-p03.PNG?raw=true)