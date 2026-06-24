
# Windows CMD Commands 

> **Command Prompt (CMD)** is a **command-line interpreter** in the Microsoft Windows operating system that allows users to interact with the computer by typing text-based commands instead of using a graphical user interface (GUI).

## Table of Contents

- [Opening the Command Prompt](#opening-the-command-prompt)
- [Navigating Directories](#navigating-directories)
- [Viewing Folder Contents with dir](#viewing-folder-contents-with-dir)
- [Creating and Removing Folders](#creating-and-removing-folders)
- [Copying and Moving Files](#copying-and-moving-files)
- [Clearing the Screen](#clearing-the-screen)
- [Checking Network Connectivity with ping](#checking-network-connectivity-with-ping)
- [Accessing System Information](#accessing-system-information)
- [Creating Batch Files](#creating-batch-files)
- [Editing Files with notepad](#editing-files-with-notepad)
- [Setting Environment Variables](#setting-environment-variables)
- [Automating Tasks with tasklist and taskkill](#automating-tasks-with-tasklist-and-taskkill)
- [Troubleshooting with chkdsk](#troubleshooting-with-chkdsk)
- [Managing Services with sc](#managing-services-with-sc)
- [System Control with shutdown](#system-control-with-shutdown)
- [Scheduling Tasks with schtasks](#scheduling-tasks-with-schtasks)
- [File Compression with compact](#file-compression-with-compact)
- [Disk Usage with diskpart](#disk-usage-with-diskpart)
- [Networking Utilities](#networking-utilities)
- [File Permissions](#file-permissions)
- [Using Wildcards](#using-wildcards)
- [Exploring Hidden Directories](#exploring-hidden-directories)
- [Customizing the Command Prompt](#customizing-the-command-prompt)
- [Advanced Debugging with fc and findstr](#advanced-debugging-with-fc-and-findstr)
- [Practical Scripts](#practical-scripts)
- [Productivity Tips](#productivity-tips)

---

## Opening the Command Prompt

| Command                                          | Description                                       |
| ------------------------------------------------ | ------------------------------------------------- |
| `Win + R → cmd`                                  | Open Run dialog, type cmd and press Enter         |
| `Win + X wait Press I (or A for Admin Terminal)` | Open Windows Terminal from the power user menu    |
| `cmd /c [command]`                               | Run a command and exit the CMD window immediately |
| `cmd /k [command]`                               | Run a command and keep the CMD window open        |

---

## Navigating Directories

| Command         | Description                                        |
| --------------- | -------------------------------------------------- |
| `cd [folder]`   | Change into a specific folder                      |
| `cd ..`         | Go up one directory level                          |
| `cd \`          | Jump to the root of the current drive              |
| `cd /d D:\path` | Change directory across different drives           |
| `pushd [path]`  | Save current location and switch to a new path     |
| `popd`          | Return to the previously saved location from pushd |

---

## Viewing Folder Contents with dir

|Command|Description|
|---|---|
|`dir`|List files and folders in the current directory|
|`dir /a`|Show all files including hidden ones|
|`dir /a:h`|Show only hidden files|
|`dir /w`|Wide view — more file names per row|
|`dir /s`|Recursive list including all subfolders|
|`dir /o:s`|Sort results by file size|
|`dir /b`|Bare format — file names only, no extra details|

---

## Creating and Removing Folders

> ⚠️ **Warning:** `rmdir /s /q` permanently deletes folders — no Recycle Bin!

|Command|Description|
|---|---|
|`mkdir [name]`|Create a new folder|
|`md [name]`|Shorthand alias for mkdir|
|`rmdir [name]`|Remove an empty folder|
|`rmdir /s /q [name]`|Remove a folder and all its contents without any prompt|

---

## Copying and Moving Files

|Command|Description|
|---|---|
|`copy [src] [dest]`|Copy a file to another location|
|`xcopy [src] [dest] /s /e`|Copy folders and all subfolders recursively|
|`robocopy [src] [dst] /mir`|Mirror-copy with built-in error handling (recommended)|
|`move [src] [dest]`|Move or rename a file|
|`del [file]`|Delete a file|
|`del /s /q [pattern]`|Delete matching files in all subfolders silently|
|`rename [old] [new]`|Rename a file (also: `ren`)|

---

## Clearing the Screen

|Command|Description|
|---|---|
|`cls`|Clear the terminal screen|

---

## Checking Network Connectivity with ping

|Command|Description|
|---|---|
|`ping [host]`|Send 4 test packets to a host|
|`ping -t [host]`|Ping continuously until manually stopped (Ctrl+C)|
|`ping -n 10 [host]`|Send exactly 10 packets|
|`ping -l 1000 [host]`|Ping with a custom 1000-byte packet size|

---

## Accessing System Information

|Command|Description|
|---|---|
|`systeminfo`|Show detailed system info including OS, RAM, and patches|
|`hostname`|Display the computer name|
|`ver`|Display the current Windows version string|
|`winver`|Open the graphical About Windows dialog|
|`ipconfig`|Show all IP addresses and network adapters|
|`ipconfig /all`|Show full network details including MAC address|

---

## Creating Batch Files

|Command|Description|
|---|---|
|`@echo off`|Suppress command echo output in a batch script|
|`echo [text]`|Print text to screen (or redirect to a file with `>`)|
|`rem [comment]`|Add a comment line in a batch file|
|`pause`|Wait for the user to press any key|
|`exit`|Exit the script or the terminal window|
|`call [script.bat]`|Run another batch file from within the current one|

---

## Editing Files with notepad

|Command|Description|
|---|---|
|`notepad [file.txt]`|Open or create a file in Notepad|
|`type [file.txt]`|Print the file contents directly in the terminal|
|`more [file.txt]`|View file content one screen at a time|
|`echo text > file.txt`|Create a file with content (overwrites existing)|
|`echo text >> file.txt`|Append text to an existing file|

---

## Setting Environment Variables

|Command|Description|
|---|---|
|`set VAR=value`|Set a variable for the current session only|
|`setx VAR value`|Set a permanent environment variable (survives restart)|
|`echo %VAR%`|Print the current value of a variable|
|`set`|List all current environment variables|
|`echo %PATH%`|Print the current system PATH variable|

---

## Automating Tasks with tasklist and taskkill

|Command|Description|
|---|---|
|`tasklist`|List all currently running processes|
|`tasklist /fi "imagename eq notepad.exe"`|Filter for a specific process by name|
|`taskkill /im notepad.exe`|Kill a process by its image name|
|`taskkill /pid [id] /f`|Force kill a process using its PID|

---

## Troubleshooting with chkdsk

> ⚠️ **Warning:** Requires administrator rights. `/f` and `/r` require a system restart on the C: drive.

|Command|Description|
|---|---|
|`chkdsk`|Check the disk for errors in read-only mode|
|`chkdsk C: /f`|Fix file system errors on the C drive|
|`chkdsk C: /r`|Locate bad sectors and recover readable data|
|`chkdsk C: /f /r /x`|Unmount and perform a full scan (runs at next boot)|

---

## Managing Services with sc

|Command|Description|
|---|---|
|`sc query`|List all currently running services|
|`sc query [name]`|Check the status of a specific service|
|`sc start [name]`|Start a service|
|`sc stop [name]`|Stop a service|
|`sc config [name] start=auto`|Configure a service to start automatically at boot|

---

## System Control with shutdown

|Command|Description|
|---|---|
|`shutdown /s /t 0`|Shut down the computer immediately|
|`shutdown /r /t 0`|Restart the computer immediately|
|`shutdown /l`|Log off the current user|
|`shutdown /a`|Abort a scheduled shutdown|
|`shutdown /h`|Hibernate the computer|

---

## Scheduling Tasks with schtasks

|Command|Description|
|---|---|
|`schtasks /query`|List all scheduled tasks|
|`schtasks /create /tn "Name" /tr cmd /sc daily /st 08:00`|Create a daily task that runs at 8:00 AM|
|`schtasks /run /tn "Name"`|Run a scheduled task immediately|
|`schtasks /delete /tn "Name" /f`|Delete a scheduled task without confirmation|

---

## File Compression with compact

|Command|Description|
|---|---|
|`compact /c [file]`|Compress a file using NTFS compression|
|`compact /u [file]`|Uncompress a previously compressed file|
|`compact /c /s [folder]`|Compress all files in a folder recursively|
|`compact`|Show the compression status of the current folder|

---

## Disk Usage with diskpart

> ⚠️ **Warning:** diskpart commands are destructive — always double-check before running!

|Command|Description|
|---|---|
|`diskpart`|Open the interactive diskpart utility|
|`list disk`|List all physical disks (run inside diskpart)|
|`list volume`|List all volumes and partitions|
|`select disk 0`|Select disk 0 to perform operations on it|
|`detail disk`|Show detailed information about the selected disk|

---

## Networking Utilities

|Command|Description|
|---|---|
|`ipconfig /flushdns`|Clear the DNS resolver cache|
|`netstat -an`|Show all active connections and listening ports|
|`nslookup [domain]`|Resolve a domain name to its IP address|
|`tracert [host]`|Trace the route packets take to reach a host|
|`netsh wlan show profiles`|List all saved Wi-Fi network profiles|
|`arp -a`|Show the ARP table mapping IPs to MAC addresses|

---

## File Permissions

|Command|Description|
|---|---|
|`icacls [file]`|Show permissions on a file or folder|
|`icacls [file] /grant User:F`|Grant full control permissions to a user|
|`icacls [file] /deny User:W`|Deny write permission for a user|
|`attrib [file]`|View file attributes such as hidden or system|
|`attrib +h [file]`|Make a file hidden|
|`attrib -h [file]`|Remove the hidden attribute from a file|

---

## Using Wildcards

|Command|Description|
|---|---|
|`dir *.txt`|List all `.txt` files in the current folder|
|`copy *.jpg D:\Backup`|Copy all JPG files to another location|
|`del *.tmp`|Delete all `.tmp` files in the current folder|
|`rename *.txt *.bak`|Rename all `.txt` files to `.bak` extension|

---

## Exploring Hidden Directories

|Command|Description|
|---|---|
|`dir /a:h`|List only hidden files and folders|
|`attrib -h -s [folder]`|Remove hidden and system attributes from a folder|
|`dir /a /s`|Recursive directory listing including all hidden items|

---

## Customizing the Command Prompt

|Command|Description|
|---|---|
|`color [attr]`|Set text and background color (e.g. `color 0A` = green on black)|
|`title [text]`|Set a custom title for the CMD window|
|`prompt $P$G`|Set the prompt to show current path followed by `>`|
|`mode con cols=120 lines=50`|Resize the CMD window to 120 columns by 50 lines|

---

## Advanced Debugging with fc and findstr

|Command|Description|
|---|---|
|`fc [file1] [file2]`|Compare two files and display their differences|
|`findstr "text" [file]`|Search for text inside a file|
|`findstr /s /i "text" *.txt`|Case-insensitive recursive search in all .txt files|
|`find "text" [file]`|Simpler string search command for a file|

---

## Practical Scripts

|Command|Description|
|---|---|
|`for %f in (*.txt) do echo %f`|Loop over all `.txt` files and print their names|
|`if exist [file] echo found`|Check if a file exists before taking action|
|`if %ERRORLEVEL%==0 echo ok`|Check the exit code of the last command|
|`goto :label` / `:label`|Jump to a labeled section within a batch file|
|`set /p NAME=Enter name:`|Prompt the user for input inside a script|

---

## Productivity Tips

|Key / Command|Description|
|---|---|
|`Tab`|Auto-complete file and folder names|
|`F7`|Show command history as a scrollable popup list|
|`↑ / ↓ Arrow keys`|Scroll through previously entered commands|
|`Ctrl + C`|Stop a currently running command|
|`doskey [alias]=[command]`|Create a shortcut alias for a longer command|
|`help [command]`|Get built-in help for any CMD command|
|`[command] /?`|Alternative help flag supported by most commands|

---

## Quick Color Reference (for `color` command)

|Code|Color|
|---|---|
|`0`|Black|
|`1`|Blue|
|`2`|Green|
|`3`|Aqua|
|`4`|Red|
|`5`|Purple|
|`6`|Yellow|
|`7`|White|
|`8`|Gray|
|`A`|Light Green|
|`B`|Light Aqua|
|`C`|Light Red|
|`E`|Light Yellow|
|`F`|Bright White|

> Usage: `color [background][foreground]` — e.g. `color 0A` = black background + light green text
