## Message format

### Nesting

![Nesting](http://img.prntscr.com/img?url=http://i.imgur.com/7kBGrKh.png)

Vertical lines represent how much the method from which the message was logged, is nested in the call stack.

### Caller class name

![Caller class name](http://img.prntscr.com/img?url=http://i.imgur.com/qg2q9sY.png)

The `@` symbol symbolized *from*, ie. class and method from within which the log method was called.

### GUID

It's an unique object identifier. If you have two exact same objects in the scene and you log a message from them, each log message will have attached a GUID number of the object that logged the message.

