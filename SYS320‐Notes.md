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
## Data Streams
### Data Streams Associated with a Command
* Standard input (stdin)
   - where command gets its input
* Standard output (stdout)
   - results from running a command
* Standard error (stderr)
   - diagnostic messages 

### Demonstrating the 3 streams
**COMMAND + REDIRECTION OPERATOR + REDIRECTION DESTINATION**<br>
`ls > lsdata.txt`<br>

The ls command accepts input from the keyboard (stdin), so it knows the redirection destination<br>
The output of ls, which normally goes to the terminal (stdout), is captured and sent instead to lsdata.txt<br>

### Handling Standard Output
- Can be sent to terminal<br>
- Can be sent to a file<br>
- Can be sent as an input to another command(piping)<br>

### Redirecting Data Stream
* Redirecting stdout
   - Overwriting: >
   - Appending: >>
* Sending input stream to a command
   - Command < input.txt
* Standard errors normally go to the terminal. Errors can be redirected to a file
   - Command 2 > errors.txt

Each has their own numerical file descriptor:<br>
stin = 0<br>
stdout = 1<br>
stderr = 2<br>

Redirecting stderr and stdout to same file<br>
**COMMAND + REDIRECT OPERATOR + TARGET FILE + STDERR FILE DESCRIPTOR + REDIRECT OPERATOR + STDOUT FILE DESCRIPTOR**<br>
ls -l course/fall > fallcourses.txt 2 > &1<br>

### Pipelines
