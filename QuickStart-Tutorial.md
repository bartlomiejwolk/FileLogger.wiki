1. At the top of the file where you want to log a message, add `#define DEBUG_LOGGER` and a using statement for *FileLogger* namespace, `using FileLogger;`.

    ![Source file header](http://img.prntscr.com/img?url=http://i.imgur.com/HWGMUxe.png)

2. Call logger method. For example, add `Logger.LogString(this, "This object's name is: {0}", name);` to the *Update* method in a *MonoBehaviour* class.

    ![Update method](http://img.prntscr.com/img?url=http://i.imgur.com/dMIUBMH.png)