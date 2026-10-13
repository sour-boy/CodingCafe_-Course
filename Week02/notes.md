1. pwd printed the full path of the directory I was currently in.
2. ls -a showed hidden files and folders, which start with a . and are not shown by plain ls.
3. In ls -l, the first column shows the file type and its permissions, such as whether the file can be read, written to, or executed.
4. coding-cafe/week02 is a relative path because it is interpreted relative to the directory I am currently in.

5. mv did two jobs: first, it moved README-backup.md into week01, and then it renamed the file to old-readme.md.

6. There are 29 folder in my PATH

7. My python3 is located at: /usr/bin/python3

8. My path may be different from the person next to me because we may have different operating systems, Python installations, or environments configured.

9. The shell said pyton3: command not found because pyton3 was not found in any of the directories listed in my PATH. This happened because the command contained a typo.

10. .venv did not appear with plain ls because its name starts with a ., making it a hidden directory.

11. (.venv) appeared at the beginning of my terminal prompt, showing that the virtual environment was activated.

12. The path changed to the Python executable inside .venv. This shows that activate modified my PATH so the shell finds the virtual environment's Python before the system Python.

13. The second list contained the requests package, along with any packages installed as its dependencies, that were not present in the first list.

14. After running deactivate, python3 pointed back to my original system Python path from Question 7.

15. ls -h displays file sizes in a more human-readable format, such as KB, MB, and GB, when used with an option that shows file sizes, such as ls -lh.

16. ctrl + C interrupts and stops the currently running program. ctrl + D sends an end-of-file signal, which usually exits the current shell or interactive program.