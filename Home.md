# Welcome to the chrome_utils wiki!
## Overall idea

Browsers are sandboxes in which users allow web developers to run active content. Most browsers provide little ability to the user to identify web sites or scripts that use excessive amounts of resources, or to constrain the use of CPU, memory, or network bandwidth. Google's chrome / chromium browser does have a GUI task manager that displays this data, and even similar data for any other mainstream browser that is also running on the machine. The task manager will even allow the user to end a misbehaving [process](https://www.chromium.org/developers/design-documents/process-models), however, using the `POSIX` `SIGSTOP` and `SIGCONT` signals can provide finer grain control.


Neither this project nor it's author is affiliated with Google. 