# Permissions

<details> 
<summary> <h2>Linux/Unix Permissions<h2> </summary>
To fully understand Linux/Unix Permissions, it's advisable to break the permissions down into seven points:

### 1. Permission Types:
   - **Read (r):** Enables reading the contents of a file or listing files in a directory.
   - **Write (w):** Permits modifying the content of a file or creating/deleting files in a directory.
   - **Execute (x):** Authorizes executing a file as a program or accessing/traversing a directory.

### 2. Permission Levels:
   - **Owner (u):** Refers to the user who owns the file or directory.
   - **Group (g):** Represents the group associated with the file or directory.
   - **Others (o):** Includes all users who are neither the owner nor in the group.

|      | Owner | Group | Others |
|------|-------|-------|--------|
| 1st. | RWX   | RX    | RX     |
| 2nd. | ---   | ---   | ---    |

### 3. Representing Permissions:
   - Permissions are represented as a 10-character string, with the first character denoting the file type.
   - Three sets of three characters represent permissions for the owner, group, and others.

### 4. Numeric Representation:
   - Read (r) is 4, Write (w) is 2, and Execute (x) is 1.
   - The sum of these values gives the numeric representation of permissions.

### 5. Changing Permissions:
   - The `chmod` command is used to modify permissions.
   - Examples: `chmod u+r file.txt`, `chmod go-w file.txt`, `chmod +x script.sh`.

### 6. Viewing Permissions:
   - The `ls -l` command provides detailed information, including permissions.

### 7. Special Permissions:
   - Set User ID (SUID), Set Group ID (SGID), and Sticky Bit are special permissions.
   - SUID allows a user to execute a program with the owner's permissions.
   - SGID allows a user to execute a program with the group's permissions.
   - Sticky Bit on directories ensures only the owner can delete or rename their files.

</details>
