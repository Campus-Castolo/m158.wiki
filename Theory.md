# Permissions

<details> 
<summary> <h2>Linux/Unix Permissions<h2> </summary>
To fully understand the Linux/Unix Permissions it's best to break them down into seven parts. The following parts are the seven most important 

### 1. **Permission Types:**
   - Read (r): Read contents of a file or list files in a directory.
   - Write (w): Modify content of a file or create/delete files in a directory.
   - Execute (x): Execute a file as a program or access/traverse a directory.

2. **Permission Levels:**
   - Owner (u): The user who owns the file or directory.
   - Group (g): The group associated with the file or directory.
   - Others (o): All users who are neither the owner nor in the group.

3. **Representing Permissions:**
   - Permissions are represented as a 10-character string, with the first character denoting the file type.
   - Three sets of three characters represent permissions for the owner, group, and others.

4. **Numeric Representation:**
   - Read (r) is 4, Write (w) is 2, and Execute (x) is 1.
   - The sum of these values gives the numeric representation of permissions.

5. **Changing Permissions:**
   - `chmod` command is used to change permissions.
   - Examples: `chmod u+r file.txt`, `chmod go-w file.txt`, `chmod +x script.sh`.

6. **Viewing Permissions:**
   - `ls -l` command shows detailed information, including permissions.

7. **Special Permissions:**
   - Set User ID (SUID), Set Group ID (SGID), and Sticky Bit are special permissions.
   - SUID allows a user to execute a program with the owner's permissions.
   - SGID allows a user to execute a program with the group's permissions.
   - Sticky Bit on directories ensures only the owner can delete or rename their files.


</details>
