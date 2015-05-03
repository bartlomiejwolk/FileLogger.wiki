## Message format

### Nesting

![Nesting](http://img.prntscr.com/img?url=http://i.imgur.com/7kBGrKh.png)

Vertical lines represent how much the method from which the message was logged, is nested in the call stack.

### Caller class name

![Caller class name](http://img.prntscr.com/img?url=http://i.imgur.com/OqY2xU7.png)

The `@` symbol symbolized *from*, ie. class and method from within which the log method was called.

### Object GUID

![Object GUID](http://img.prntscr.com/img?url=http://i.imgur.com/TMNs8Fb.png)

It's an unique object identifier. If you have two exact same objects in the scene and you log a message from them, each log message will have attached a unique GUID number of the object that logged the message.

### Parent class name

![Parent class name](http://img.prntscr.com/img?url=http://i.imgur.com/lGrGTkN.png)

The `<-` symbol represents a class that is one level belowe the *caller class* in the stack trace.