### Find tasks running on a port and kill it
* netstat -ano | findstr :4444
* taskkill /PID 8620 /F
* (8620 is process id in this example)