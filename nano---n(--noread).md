**Explanation:** Treat any name given on the command line as a new file. This allows nano to write to named pipes: it will start with a blank buffer, and will write to the pipe when the user saves the "file". This way nano can be used as an editor in combination with for instance gpg without having to write sensitive data to disk first.


**Command to be written:** nano -n rahul.txt

**Snap:**

* After running the command :

`Content`

![](https://github.com/Raahul-105/Unix-and-Shell-Programming-16CS33/blob/master/ant-naft.PNG?raw=true)

`After using -n command option,only writing in it is allowed not the reading`

![](https://github.com/Raahul-105/Unix-and-Shell-Programming-16CS33/blob/master/ant-nread.PNG?raw=true)