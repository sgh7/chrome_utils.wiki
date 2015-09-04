# Welcome to the chrome_utils wiki!
## Overall idea

Browsers are sandboxes in which users allow web developers to run active content. Most browsers provide little ability to the user to identify web sites or scripts that use excessive amounts of resources, or to constrain the use of CPU, memory, or network bandwidth. Google's chrome / chromium browser does have a GUI task manager that displays this data, and even similar data for any other mainstream browser that is also running on the machine. The task manager will even allow the user to end a misbehaving [process](https://www.chromium.org/developers/design-documents/process-models), however, using the `POSIX` `SIGSTOP` and `SIGCONT` signals can provide finer grain control.

The `chrome_throttle.py` command provides a primitive ability to stop and continue the browser in a `POSIX` environment (currently only certain recent Linux distributions are supported) from the command line. Even if future versions of the task manager were to support this functionality, this allows this ability from outside the browser.

The `chrome_history.py` command helps to extract the browser history.  The browser will allow the user to retrieve access to recently closed windows upon restart.  This is less than ideal as the first thing that the user may want to do after opening the first window is to close selected tabs from it, then go onto the next window which is pushed down by the tabs that the user has just closed!


Neither this project nor it's author is affiliated with Google. 