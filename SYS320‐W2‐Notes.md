- [[Home]]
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
* The pipeline feature allows us to use the output of a command and use that as the input of another command<br>
* Syntax: Command1 | Command2<br>
* Ex: ls | cat<br>
   - Cat will read the files ls displays<br>
### Helpful Commands
* grep
   - searches the text for the lines matching a sepcified pattern or regular expression
   - Ex: grep "error" logs.txt
* sort
   - organizes lines alphabetically, numerically, or according to criteria given in command
   - Ex: sort students.txt
* uniq
   - Searches sorted lines of text, for lines matching a specified pattern or regular expression, be default removing all duplicates.
   - Ex: sort tickets.txt | uniq
* wc
   - Counts lines, words, and bytes, or characters in files or input.
   - Ex: wc <filename>
   - Ex: grep -o '\w*o\w*' output.txt | wc
* cut 
   - Is a useful command for extracting specific parts of each line of data
   - Consider data in a table format; cut keeps some columns and ignores others
   - Ex: cut -d: -f3 example.txt
   - -d means delimiter is : and the field is 3
   - Ways to cut: 
      * Extracting delimited column/fields: `cut -d, -f2 data.csv`
      * Extracting based on character position: `cut -c1-5 data.txt`
      * Extracting byte position `cut -b 1-5 file.txt`
      * When cutting, use "-f 1-5" for 1 through 5 and "-f 1,5" for 1 and 5
      * If a delimiter is not specified, cut will use TAB as the default delimiter
