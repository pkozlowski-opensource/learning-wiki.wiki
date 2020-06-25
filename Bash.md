## Special variables
* `echo $?` - print exit status of the last executed command

## Useful bash commands / builtins
### Env
* `declare` - manage defined variables, functions etc.
* `complete` - bash auto-completion

### Executables
* `which -a [executable name]` - find all paths to [executable name]
* `type -a [executable name]` - prints type (executable, builtin etc.) and its path in case of sth on the path

### Disk / filesystem
* `du -sh ~` - summarize disk usage of each FILE, recursively for directories
* `df -h` - display free disk space
* `lsof` - lists open files
* `tree` - list contents of directories in a tree-like format

### Processes / jobs
* `top` - display and update sorted information about processes
* `ps -ax` - process status
* `lsof -i :port` - check who is listening on `port` (needs sudo)
* `kill -9 PID` - kill a process by `PID` (needs sudo)

### Other
* `time [other command]` - measure execution time (and other details) of the [other command] 

## Keyboard shortcuts
### Navigation
* `ctrl+a` - go to begining of a line
* `ctrl+e` - go to the end of a line

### Editing
* `ctrl+u` - delete everything to the begining of the current line
* `ctrl+k` - delete everything to the end of the current line
* `ctrl+w` - delete the begining of the current word
