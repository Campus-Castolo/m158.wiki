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

<details> 
<summary> <h2>CMS DB Connection</summary>

# Übungen CMS-DB Connection

Verstehen Sie, wie und wann CMS-Applikationen eine Verbindung zu Datenbanken herstellen und wie der Ablauf vom Aufruf einer Webanwendung bis zur Datenbankabfrage ist.



## Übung 1

![Beispiel Super-CMS](C:\GIT\M158\04_Unterrichtsressourcen\03_Übungen\CMS-DB-connect\Beispiel Super-CMS.png)

> [!IMPORTANT]
>
> Erklären Sie in 9 Schritten was passiert, wenn eine Benutzerin oder ein Benutzer das CMS https://supercms.ch im Browser öffnet (ohne DNS). 
>
> Versuchen Sie pro Schritt eine Verbindung in der Grafik zu machen.





## Übung 2

![Beispiel phpMyAdmin](C:\GIT\M158\04_Unterrichtsressourcen\03_Übungen\CMS-DB-connect\Beispiel phpMyAdmin.png)

> [!IMPORTANT]
>
> Erklären Sie in 9 Schritten was passiert, wenn der Administrator über https://supercms.ch/phpmyadmin eine Datenbankanpassung machen möchte. Versuchen Sie pro Schritt eine Verbindung in der Grafik zu machen.



## Übung 3

Überlegen Sie wo die folgenden Technoligien/Protokolle in der Grafik im Einsatz sind

- https
- mysqli
- ext4

und tragen Sie dies bei den passenden Verbindungen ein.



## Übung 4

Passen Sie die DB-Config Datei auf die Umgebung aus dem Bild an. Speichern Sie die angepasste Config-Datei ins Repository
'+


</details>