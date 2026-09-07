# Lecture 1
## Identity and Permissions in Linux
ID - returns uid, group id, primary group, and what groups you belong to.<br>
ls -l outputs a full list of permissions for:
-rwx rwx rwx
* File(read, write, execute)
* Directory(list contents, create/delete/rename entries, traverse/access)<br>
```
rwx rwx rwx
|    |   |__ other
|    |__ group
|__owner
```

**Permissions as numbers:<br>**
r = 4<br>
w = 2<br>
x = 1<br>
owner permissions = 4 + 2 + 1 = 7<br>

**To change permissions:<br>**
chmod 754 file.txt<br>
* owner = rwx<br>
* group = r-x<br>
* other = r--<br>

You need admin permissions to change the permissions of a file.<br>

# Lecture 2
### Data Streams Associated with a Command
* standard input (stdin)
   - where command gets its input
* standard output (stdout)
   - results from running a command
* standard error (stderr)
   - diagnostic messages 

### Demonstrating the 3 streams
**COMMAND + REDIRECTION OPERATOR + REDIRECTION DESTINATION**<br>
ls > lsdata.txt

The ls command accepts input from the keyboard (stdin), so it knows the redirection destination
The output of ls, which normally goes to the terminal (stdout), is captured and sent instead of lsdata.txt
