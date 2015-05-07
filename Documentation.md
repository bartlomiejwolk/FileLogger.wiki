## Message format

### Nesting

![Nesting](https://github.com/bartlomiejwolk/filelogger/blob/master/Resources/Documentation/nesting.png)

Vertical lines represent how much the method from which the message was logged, is nested in the call stack.

### Caller class name

![Caller class name](https://github.com/bartlomiejwolk/filelogger/blob/master/Resources/Documentation/caller_class_name.png)

The `@` symbol symbolized *from*, ie. class and method from within which the log method was called.

### Object GUID

![Object GUID](https://github.com/bartlomiejwolk/filelogger/blob/master/Resources/Documentation/guid.png)

It's an unique object identifier. If you have two exact same objects in the scene and you log a message from them, each log message will have attached a unique GUID number of the object that logged the message.

### Parent class name

![Parent class name](https://github.com/bartlomiejwolk/filelogger/blob/master/Resources/Documentation/parent_class_name.png)

The `<-` symbol represents a class that is one level belowe the *caller class* in the stack trace.