# Resource Locators

<details> 
<summary> <h2>Windows UNC Repetition Tasks</summary>

### Windows Environment

**Task 1**

Create the UNC path  to the share  data using the IP address

           \\10.1.42.10\Daten\

**Task 2**

Create the UNC path to the folder GL  on the share data using the IP address

           \\10.1.42.10\Daten\Abteilungen\GL

**Task 3**

Create the UNC path to the folder SEK on the share data using the hostname

           \\DC1-zh\Daten\Abteilungen\SEK

**Question 1**

Is the following path valid?

\\DC1-ZH\Daten\abteilungen\it\bin

_**Yes, the following path is valid**_

**Question 2**

Is the following path valid?

\\dc1-zh.modul.tbz\Daten Abteilungen\IT\Bin

_**No, the following path is not valid**_

</details>

---

<details> 
<summary> <h2>Linux UNC Repetition Tasks</summary>

### Linux Environment

**Task 4**

Create the UNC path using the FQDN to the folder IT on the share data.

           //DC1-zh.Modul.tbz/Daten/Abteilungen/IT

**Task 5**

Create the UNC path using the hostname to the folder IT on the share IT.

           //DC1-zh/Daten/Abteilungen/IT      

**Task 6**

Create the UNC path using the IP address to the folder BIN on the share IT.

           //10.1.42.10/IT/Bin

**Questions**

**Question 1**

Is the following path valid?

```
//DC1-ZH/Daten/abteilungen/it/bin
```

_**No, the path is invalid because Linux is case sensitive**_

**Question 2**

Is the following path valid?

```
//dc1-zh.modul.tbz/Daten/abteilungen/it/bin
```

_**No, the path is invalid because Linux is case sensitive**_

**Question 3**

Is the following path valid?

```
//dc1-zh.modul.tbz/Daten/Abteilungen/IT/Bin
```

_**Yes, the path is valid because the path is written the right way**_

</details>

---

