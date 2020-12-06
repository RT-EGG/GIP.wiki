# About
GIP can receive some arguments when launch application from other application.

### "-t" "--task"
The list of process run after launch application autmatically.

GIP can receive multiple processes, reqested by ";" separated string.

For example...

> GIP.exe -t "C:\task1.gip;C:task2.gip"

### "-l" "--log"
Path to export log file to export. Log file will be exported as new text file.

For example...

> GIP.exe -l "C:\GIP\log.log"

### "min"
If this specified, GIP will launch with minimumized window. This is used to run application in background.

For example...

> GIP.exe -t "C:\task.gip" min

### autocls
If this and task specified, GIP will close after run all tasks automatically.

For example...

> GIP.exe -t "C:\task.gip" autocls
