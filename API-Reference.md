API Reference
-------------------

- LogString(**string** format, **params object[]** paramList)   
    Output custom text. Example: `Logger.LogString("This object's name is: {0}", name);` or `Logger.LogString("some text");`

- LogString(**object** objectreference, **string** format, **params object[]** paramList)   
    Output custom text and display object GUID. Example: `Logger.LogString(this, "This object's name is: {0}", name);`

- LogCall()
- LogCall(**object** objectReference)
- LogResult(**object** result)
- LogResult(**object** result, **object** objectReference)
- LogStackTrace()
- StartLogging()
- StopLogging()
- ClearLogFile()