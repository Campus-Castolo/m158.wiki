# Permissions

<details> 
<summary> <h2>Linux/Unix Permissions</summary>
To fully understand Linux/Unix Permissions, it's advisable to break the permissions down into seven points:

### 1. Permission Types:
   - **Read (r):** Enables reading the contents of a file or listing files in a directory.
   - **Write (w):** Permits modifying the content of a file or creating/deleting files in a directory.
   - **Execute (x):** Authorizes executing a file as a program or accessing/traversing a directory.

---

### 2. Permission Levels:
   - **Owner (u):** Refers to the user who owns the file or directory.
   - **Group (g):** Represents the group associated with the file or directory.
   - **Others (o):** Includes all users who are neither the owner nor in the group.

|      | Owner | Group  | Others |
|------|-------|--------|--------|
| 1st. | RWX   | R-X    | R-X    |
| 2nd. | ---   | ---    | ---    |

This is a representation of the permissions of a file or directory in linux/unix.<br>
The first example would mean that the owner has full access; read, write and execute; Groups have only read and execute; Other Users only have read and execute

The second example would mean that only the root user has access.

---

### 3. Representing Permissions:
   - Permissions are represented as a 10-character string, with the first character denoting the file type.
   - Three sets of three characters represent permissions for the owner, group, and others.

| File Type | Owner | Group | Others |
|-----------|-------|-------|--------|
| `-`       | `rwx` | `r-x` | `r--`  |
| `d`       | `rwx` | `r-x` | `r--`  |

In the first example:
- The file type is represented by `-`, indicating a regular file.
- The owner has read (`r`), write (`w`), and execute (`x`) permissions.
- The group has read (`r`) and execute (`x`) permissions.
- Others have only read (`r`) permission.

In the second example:
- The file type is represented by `d`, indicating a directory.
- The owner has read (`r`), write (`w`), and execute (`x`) permissions.
- The group has read (`r`) and execute (`x`) permissions.
- Others have only read (`r`) permission.


---

### 4. Numeric Representation:
   - Read (r) is 4, Write (w) is 2, and Execute (x) is 1.
   - The sum of these values gives the numeric representation of permissions.

To best understand numeric representation, I'll use an example:

```bash
chmod 700 file.txt
```
This will allow the `Owner` of the file full access to `file.txt`. Let's say that you want to set the group and other users permission to read and execute. You have to `add` the `numeric values` of `read` and `execute` together, then you get `5`. Since 4+1 = 5. The you use the chmod command to change the permissions:

```bash
chmod 755 file.txt
```

---

### 5. Changing Permissions:
The `chmod` command is a command to change permission levels to a file or directory for the different Groups (Owner, Group, Others)

- **`chmod u+r file.txt`**
  - This command adds read (`r`) permission for the owner (user) of the file `file.txt`. The `u` specifically refers to the user or owner.

- **`chmod go-w file.txt`**
  - This command removes write (`w`) permission for both the group (g) and others (o) from the file `file.txt`. Here, `g` represents the group, and `o` represents others (everyone else who is not the owner or in the group).

- **`chmod +x script.sh`**
  - This command adds execute (`x`) permission for everyone (user, group, and others) to the script file `script.sh`. The `+` is used to add the specified permission to all three levels simultaneously.

---

### 6. Viewing Permissions:
   - The `ls -l` command provides detailed information, including permissions.

```bash
$ ls -l example.txt
-rw-r--r-- 1 user1 group1 1024 Feb 27 12:34 example.txt
```

---

### 7. Special Permissions:

Special permissions in Unix/Linux, namely Set User ID (SUID), Set Group ID (SGID), and Sticky Bit, serve specific purposes:

- **Set User ID (SUID):**
  - Think of SUID as a special permission that lets a user execute a program with the same privileges as the owner of that program.
  - For example, if a user runs a program with SUID set, the program executes with the permissions of the file's owner, regardless of who runs it. This can be useful for situations where elevated privileges are required for specific tasks.

- **Set Group ID (SGID):**
  - SGID is another special permission, but it applies to groups. With SGID set on a program, a user can execute the program with the group's permissions.
  - Similar to SUID, SGID allows users to temporarily gain group permissions when running specific programs. It is often used in scenarios where multiple users need to work collaboratively on files within a shared group.

- **Sticky Bit on Directories:**
  - The Sticky Bit is a special permission applied to directories. Its primary purpose is to ensure that only the owner of a file within that directory can delete or rename their own files.
  - In shared directories, where multiple users may have write access, the Sticky Bit prevents users from accidentally or maliciously removing or renaming each other's files. It promotes a level of control and privacy within shared spaces.

In essence, these special permissions provide additional control and security measures in Unix/Linux systems, allowing users to execute programs with specific privileges or ensuring privacy and ownership in shared directory environments.

</details>

---

<details> 
<summary> <h2>Windows Permissions</summary>
To fully understand how permissions under Windows work it's best to boil them down to 10 different topics:

### 1. Types of Permissions:

| Permission      | Description                           |
| --------------- | ------------------------------------- |
| Read            | Allows users to view the file content. |
| Write           | Permits users to modify file contents. |
| Execute         | Grants the ability to run executable files or scripts. |
| Delete          | Allows users to remove a file or folder. |
| Full Control    | Provides all the above permissions, including the ability to change permissions. |

### 2. Permission Inheritance:

Permissions are inherited from parent to child objects in a hierarchical structure. This means that if a folder has specific permissions, the files and subfolders within it inherit those permissions. However, these inherited permissions can be overridden at the child object level to provide more granular control.

### 3. Ownership:

Each file or folder in Windows has an owner. The owner is typically the user who created the file or folder, and they have the right to change permissions and assign ownership to others.

### 4. Security Principals:

Security principals are entities to which permissions are assigned. They can be users, groups, or computer accounts. Using groups can simplify permission management by allowing multiple users to be assigned the same set of permissions.

### 5. Access Control Lists (ACLs):

Access Control Lists (ACLs) are lists of permissions attached to objects like files or folders. ACLs specify who can access the object and what actions are allowed. Each entry in an ACL is an Access Control Entry (ACE) that contains a security principal and its associated permissions.

### 6. Effective Permissions:

Effective permissions for a user are determined by combining permissions from various sources. This includes explicit permissions, inherited permissions, and group memberships. The final set of effective permissions reflects the user's overall access rights.

### 7. Permission Denial and Allowance:

In Windows permissions, deny permissions take precedence over allow permissions. If a user is explicitly denied a permission, it overrides any allow permissions. Conversely, explicit allow permissions grant specific rights to a user or group.

### 8. Auditing:

Windows provides auditing features that enable administrators to track and log file/folder access events. Auditing helps in monitoring and investigating security incidents by providing a detailed record of who accessed what and when.

### 9. Shared Resources:

When sharing resources over a network, share permissions and NTFS permissions work together. Share permissions control access over the network, while NTFS permissions control access locally. Additional permissions may be set for network access, ensuring a comprehensive security strategy.

### 10. Command-Line Tools:

Windows provides command-line tools for managing permissions. Two commonly used tools are:

- `icacls`: Used to display or modify Access Control Lists (ACLs) for files and folders.
  
  ```bash
  icacls "C:\Example\File.txt" /grant Users:(RX)
  ```

- `takeown`: Used to take ownership of files or folders.

  ```bash
  takeown /F "C:\Example\Folder" /R /A
  ```

These command-line tools provide administrators with powerful options for managing permissions and ownership directly from the command prompt.

</details>

---

# Resource Locators

<details> 
<summary> <h2>Windows UNC</summary>

### What is a UNC
UNC (Universal Naming Convention) used for pointing at a network resource be it files or a directory. Its standardized writing is the following:

          \\Servername\Share\Path

or

          \\IP-Address\Share\Path

### Managing Access under Windows
Access can be managed over AD DS given the infrastructure is capable to do so, if not you can just edit the share permissions of the drive and edit them from there manually.

[### Repetition Windows]()

</details>

---

<details> 
<summary> <h2>Linux UNC</summary>

### What is a UNC
UNC (Universal Naming Convention) used for pointing at a network resource be it files or a directory. Its standardized writing is the following:

          //Servername/Share/Path

or

          //IP-Address/Share/Path

### Managing Access under linux
Access can be managed either by utilizing command like `chown` and `chmod` or they can be managed of AD DS; albeit unorthodox for linux system to use Windows User Management Tools it is possible to do so with samba.

[### Repetition] (inux]()

</details>

---

<details> 
<summary> <h2>File Path Windows</summary>

Windows uses `drive letters` and `backslashes` to form a path to a file; see example;

        C:\ShortPath\File.txt


In this example:

- `C:` represents the drive letter.
- `\ShortPath\` is a concise directory structure.
- `File.txt` is the name of the file.

Keeping file paths short and simple can make them more manageable and less prone to errors. Avoid using excessively long names for folders or files, and try to organize your file structure in a way that reflects clarity and simplicity.

</details>

---

<details> 
<summary> <h2>File Path Linux</summary>

Linux has a slightly different writing style with removing the drive letter and using `/` instead of `\` to form a path to a file; see example;

```
/home/user/shortpath/file.txt
```

In this example:

- `/home/user/` represents the home directory of a user.
- `shortpath/` is a concise directory structure.
- `file.txt` is the name of the file.

Similarly to Windows, the key is to avoid overly long directory or file names and to structure your file system in a way that is intuitive and easy to navigate. Short and meaningful names can enhance readability and reduce the likelihood of errors when working with file paths in a Linux environment.

</details>