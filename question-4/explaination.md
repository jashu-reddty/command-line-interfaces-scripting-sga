# Command Explanations

1. `lsof -u $(whoami) | head -n 15`

   **Explanation:** This command listed the first 15 open files and processes for my current user (**jashwanth**). I observed that the active **bash** shell and its associated libraries and file descriptors were currently open.

2. `ls -la /proc/$$/fd`

   **Explanation:** This command displayed the file descriptors for my current shell session. It showed that standard input (0), standard output (1), and standard error (2) were all linked to **/dev/pts/0**.

3. `ls /fake_directory > standard_out.txt 2> error_out.txt`

   **Explanation:** This command redirected standard output to **standard_out.txt** and redirected the error message to **error_out.txt** while attempting to access a directory that does not exist.

4. `cat error_out.txt`

   **Explanation:** This command displayed the contents of the error log. It confirmed that the error message **"ls: cannot access '/fake_directory': No such file or directory"** was successfully redirected into the file.

5. `ulimit -a`

   **Explanation:** This command displayed all resource limits for the current shell session. I observed limits such as the maximum number of open files (**1024**), stack size, memory limits, and process limits.