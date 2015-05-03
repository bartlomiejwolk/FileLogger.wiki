1. At the top of the file where you want to log a message, add `#define DEBUG_LOGGER` and a using statement for *FileLogger* namespace, `using FileLogger;`.

    ![Source file header](http://img.prntscr.com/img?url=http://i.imgur.com/HWGMUxe.png)

    Comment-out the `DEBUG_LOGGER` directive before making a build.

2. Call logger method. For example, add `Logger.LogString(this, "This object's name is: {0}", name);` to the *Update* method in a *MonoBehaviour* class.

    ![Update method](http://img.prntscr.com/img?url=http://i.imgur.com/dMIUBMH.png)

    **`this` param is optional*

3. In Unity editor, enter play mode. You'll see something like this in the *Console* window:

    ![Console window](http://img.prntscr.com/img?url=http://i.imgur.com/HAn0iHn.png)

4. Exit play mode and open `log.txt` in the project root. You can use an external log viewer, like the open source [LogExpert](https://logexpert.codeplex.com/). It should look like this:

    ![LogExpert view](http://img.prntscr.com/img?url=http://i.imgur.com/ej2HBeK.png)

    See [Detailed info](Detailed info) page for detailed description of the output message format.