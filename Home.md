Basic Linux Commands with Examples
In this Linux cheat sheet, we will cover all the most important Linux commands, from the basics to the advanced. We will also provide some tips on how to practice and learn Linux commands. This cheat sheet is useful for Beginners and Experience professionals.
![image](https://github.com/Sharon-thamballa/Linux/assets/168265833/28d6a0af-dd9d-41e4-8f26-0636c7cb9fdd)
<html>
<body>
<!--StartFragment--><div class="markdown-heading" style="box-sizing: border-box; position: relative; color: rgb(230, 237, 243); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 class="heading-element" style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--borderColor-muted, var(--color-border-muted));">1. File and Directory Operations Commands</h2><a id="user-content-1-file-and-directory-operations-commands" class="anchor" aria-label="Permalink: 1. File and Directory Operations Commands" href="https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/wiki/Linux-Bassics-Command#1-file-and-directory-operations-commands" style="box-sizing: border-box; background-color: transparent; color: var(--fgColor-accent, var(--color-accent-fg)); text-decoration: underline; float: left; padding-right: 4px; margin: auto; line-height: 1; position: absolute; top: 19px; left: -28px; display: flex; width: 28px; height: 28px; border-radius: 6px; opacity: 0; justify-content: center; align-items: center; transform: translateY(calc(-50% - 0.3rem)); text-underline-offset: 0.2rem;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(230, 237, 243); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">File and directory operations are fundamental in working with the Linux operating system. Here are some commonly used File and Directory Operations commands:</p>
Command | Description | Options | Examples
-- | -- | -- | --
ls | List files and directories. | - -l: Long format listing.- -a: Include hidden files hidden ones- -h: Human-readable file sizes. | - ls -l displays files and directories with detailed information.- ls -a shows all files and directories, including- ls -lh displays file sizes in a human-readable format.
cd | Change directory. |   | - cd /path/to/directorychanges the current directory to the specified path.
pwd | Print current working directory. |   | - pwd displays the current working directory.
mkdir | Create a new directory. |   | - mkdir my_directorycreates a new directory named “my_directory”.
rm | Remove files and directories. | - -r: Remove directories recursively.- -f: Force removal without confirmation. | - rm file.txtdeletes the file named “file.txt”.- rm -r my_directorydeletes the directory “my_directory” and its contents.- rm -f file.txtforcefully deletes the file “file.txt” without confirmation.
cp | Copy files and directories. | - -r: Copy directories recursively. | - cp -r directory destination copies the directory “directory” and its contents to the specified destination.- cp file.txt destination copies the file “file.txt” to the specified destination.
mv | Move/rename files and directories. |   | - mv file.txt new_name.txt renames the file “file.txt” to “new_name.txt”.- mv file.txt directory moves the file “file.txt” to the specified directory.
touch | Create an empty file or update file timestamps. |   | - touch file.txt creates an empty file named “file.txt”.
cat | View the contents of a file. |   | - cat file.txt displays the contents of the file “file.txt”.
head | Display the first few lines of a file. | - -n: Specify the number of lines to display. | - head file.txt shows the first 10 lines of the file “file.txt”.-  head -n 5 file.txt displays the first 5 lines of the file “file.txt”.
tail | Display the last few lines of a file. | - -n: Specify the number of lines to display. | - tail file.txt shows the last 10 lines of the file “file.txt”.- tail -n 5 file.txt displays the last 5 lines of the file “file.txt”.
ln | Create links between files. | - -s: Create symbolic (soft) links. | - ln -s source_file link_name creates a symbolic link named “link_name” pointing to “source_file”.
find | Search for files and directories. | - -name: Search by filename.- -type: Search by file type. | - find /path/to/search -name “.txt”* searches for all files with the extension “.txt” in the specified directory.

<!--EndFragment-->
</body>
</html>
1. File and Directory Operations Commands
File and directory operations are fundamental in working with the Linux operating system. Here are some commonly used File and Directory Operations commands:

Command	Description	Options	Examples
[ls](https://www.geeksforgeeks.org/ls-command-in-linux/)	List files and directories.	- -l: Long format listing.
- -a: Include hidden files hidden ones
- -h: Human-readable file sizes.	- ls -l 
displays files and directories with detailed information.
- ls -a 
shows all files and directories, including
- ls -lh 
displays file sizes in a human-readable format.
[cd](https://www.geeksforgeeks.org/cd-command-in-linux-with-examples/)	Change directory.		- cd /path/to/directory
changes the current directory to the specified path.
[pwd](https://www.geeksforgeeks.org/pwd-command-in-linux-with-examples/)	Print current working directory.		- pwd 
displays the current working directory.
[mkdir](https://www.geeksforgeeks.org/mkdir-command-in-linux-with-examples/)	Create a new directory.		- mkdir my_directory
creates a new directory named “my_directory”.
[rm](https://www.geeksforgeeks.org/rm-command-linux-examples/)	Remove files and directories.	- -r: Remove directories recursively.
- -f: Force removal without confirmation.	- rm file.txt
deletes the file named “file.txt”.
- rm -r my_directory
deletes the directory “my_directory” and its contents.
- rm -f file.txt
forcefully deletes the file “file.txt” without confirmation.
[cp](https://www.geeksforgeeks.org/cp-command-linux-examples/)	Copy files and directories.	- -r: Copy directories recursively.	- cp -r directory destination 
copies the directory “directory” and its contents to the specified destination.
- cp file.txt destination 
copies the file “file.txt” to the specified destination.
[mv](https://www.geeksforgeeks.org/mv-command-linux-examples/)	Move/rename files and directories.		- mv file.txt new_name.txt 
renames the file “file.txt” to “new_name.txt”.
- mv file.txt directory 
moves the file “file.txt” to the specified directory.
[touch](https://www.geeksforgeeks.org/touch-command-in-linux-with-examples/)	Create an empty file or update file timestamps.		- touch file.txt 
creates an empty file named “file.txt”.
[cat](https://www.geeksforgeeks.org/cat-command-in-linux-with-examples/)	View the contents of a file.		- cat file.txt 
displays the contents of the file “file.txt”.
[head](https://www.geeksforgeeks.org/head-command-linux-examples/)	Display the first few lines of a file.	- -n: Specify the number of lines to display.	- head file.txt 
shows the first 10 lines of the file “file.txt”.
-  head -n 5 file.txt 
displays the first 5 lines of the file “file.txt”.
[tail](https://www.geeksforgeeks.org/tail-command-linux-examples/)	Display the last few lines of a file.	- -n: Specify the number of lines to display.	- tail file.txt 
shows the last 10 lines of the file “file.txt”.
- tail -n 5 file.txt 
displays the last 5 lines of the file “file.txt”.
[ln](https://www.geeksforgeeks.org/ln-command-in-linux-with-examples/)	Create links between files.	- -s: Create symbolic (soft) links.	- ln -s source_file link_name 
creates a symbolic link named “link_name” pointing to “source_file”.
[find](https://www.geeksforgeeks.org/find-command-in-linux-with-examples/)	Search for files and directories.	- -name: Search by filename.
- -type: Search by file type.	- find /path/to/search -name “.txt”* 
searches for all files with the extension “.txt” in the specified directory.