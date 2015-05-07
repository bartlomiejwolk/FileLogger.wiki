1. At the top of the file where you want to log a message, add `#define DEBUG_LOGGER` and a using statement for *FileLogger* namespace, `using FileLogger;`.

    ![Source file header](https://github.com/bartlomiejwolk/filelogger/blob/master/Resources/QuickStart/namespace.png)

    Comment-out the `DEBUG_LOGGER` directive before making a build.

2. Call logger method. For example, add `Logger.LogString(this, "This object's name is: {0}", name);` to the *Update* method in a *MonoBehaviour* class.

    ![Call log method](https://github.com/bartlomiejwolk/filelogger/blob/master/Resources/QuickStart/logstring.png)

    **`this` param is optional*

3. In Unity editor, enter play mode. You'll see something like this in the *Console* window:

    ![Console window](https://github.com/bartlomiejwolk/filelogger/blob/master/Resources/QuickStart/console.png)

4. Exit play mode and open `log.txt` in the project root. You can use an external log viewer, like the open source [LogExpert](https://logexpert.codeplex.com/). It should look like this:

    ![LogExpert](https://github.com/bartlomiejwolk/filelogger/blob/master/Resources/QuickStart/logexpert.png)

    See [Documentation](Documentation) page for detailed description of the output message format.