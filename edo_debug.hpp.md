# Initialization

### No Init
By default, **No initialization** is required.\

Logging using [_Macros_](https://github.com/mrouffet/Edo/wiki/edo_debug.hpp#macros) will automatically output in the console (simple logging, no colors).
```cpp
EDO_LOG("Hello, World!");
```
```
[18:44:14][0] {Normal - Default}   main.cpp:50 - int main()
Msg:    Hello, World!
```

However, for **custom implementation** and **advanced logging**, multiple initializations are possible:

### Callback Init
Logger callback is init by default with simple console output.\
For **simple** custom logging, set the callback to your custom implementation:
```cpp
void MyCustomLogCallback(edo::Log _log);

edo::Debug::logCB = MyCustomLogCallback;
```

### Logger Fast Init
For **advanced** logging with fast init, simply use:
```cpp
edo::Debug::InitDefaultLogger(); // Single-thread (thread-unsafe) logger.

// OR

edo::Debug::InitDefaultLoggerThread(); // Multi-thread (safe) logger.
```
This will enable by default **console colors** and **file** logging.

### Logger Full Init
Create the Logger variable (extensible) and register it to the static instance:
```cpp
edo::Logger myLogger; // Single-thread (thread-unsafe) logger.

// OR

edo::LoggerThread myLogger; // Multi-thread (safe) logger.

// Register logger to static instance.
edo::Debug::logger = &myLogger;
```
Add [_LogStream_](https://github.com/mrouffet/Edo/wiki/edo_debug.hpp#logstreams)s (extensible) output to the logger:
```cpp
// Output to console with colors.
edo::ConsoleLogStream& cslStream = myLogger.CreateSteam<edo::ConsoleLogStream>();

// Output to file (default Log/Log.txt).
edo::FileLogStream& fileStream = myLogger.CreateSteam<edo::FileLogStream>("Log/my_log.txt");
```


# LogLevel
Log levels are used to filter logs by severity level.\
Levels are available through the `edo::LogLevel` enum class with the values:
- `Verbose`: Verbosity level used for extra-details debugging purpose
- `Normal`: Default level, used for fast debugging.
- `Info`: Initialization/Uninitialization, resource creation/destruction information logging.
- `Warning`: Code generated a warning which might cause a potential issue: implementation should be checked.
- `Error`: Error as occurred: serious debugging is required.
- `AssertSuccess`: Assertion test resulted in **success**. Exception **not thrown** but log is still available for extra-debugging purpose.
- `AssertFailure`: Assertion test resulted in **failure**. Force log exception despite any parameters before throw.

## Enabling/Disabling LogLevel
### Global
The functions `EnableLogLevel` and `DisableLogLevel` are accessible from the **Logger class** to enable/disable a log level in all registered streams.\
Example:
```cpp
// Disable Warning LogLevel for all streams.
edo::Debug::logger->DisableLogLevel(edo::LogLevel::Warning);

// Enable AssertionSuccess LogLevel for all streams.
edo::Debug::logger->EnableLogLevel(edo::LogLevel::AssertionSuccess);
```

### Per-Stream
A `levelFlags` is accessible in each [`LogStream`](https://github.com/mrouffet/Edo/wiki/edo_debug.hpp#logstream) to control whether or not a log with this level should be output in this stream.\
Example:
```cpp
// Create and register LogStream.
edo::ConsoleLogStream& cslStream  = edo::Debug::logger->CreateLogStream<edo::ConsoleLogStream>();

// Remove warning level.
cslStream.levelFlags &= ~SA::LogLevel::Warning;

// Add AssertionSuccess level.
cslStream.levelFlags |= SA::LogLevel::AssertionSuccess;
```


# LogChannel
A LogChannel is a **string** composed of **sub-channels** with **separators** (`./_-\|`).\
When specifying a channel with the log macro, **no** `"` are required.\
Example:
```cpp
EDO_LOG("Hello", Normal, MyGlobalChannel.MySubChannel);
```
```
[19:2:10][0] {Normal - MyGlobalChannel/MySubChannel}    main.cpp:53 - int main()
Msg:    Hello
```
In order for a LogChannel to be **enabled**, all sub-channels parents must be **enabled**.\
Example:
```cpp
// Output only if "EDO", "EDO.RHI", "EDO.RHI.Vulkan", and "EDO.RHI.Vulkan.Texture" are enabled.
EDO_LOG("Texture Created.", Info, EDO.RHI.Vulkan.Texture);

// Disable all sub-channels children of "EDO.RHI".
edo::Debug::logger->DisableLogChannel(L"EDO.RHI");
```
## Enabling/Disabling LogChannel
### Global
The functions `EnableLogChannel` and `DisableLogChannel` are accessible from the **Logger class** to enable/disable a log channel in all registered streams.\
Example:
```cpp
// Disable 'MyAPI/MyChannel1' LogChannel for all streams.
edo::Debug::logger->DisableLogChannel(L"MyAPI/MyChannel1");

// Enable 'MyAPI/MyChannel2' LogChannel for all streams.
edo::Debug::logger->EnableLogChannel(L"MyAPI/MyChannel1");
```
### Per-Stream
A `channelFilter` is accessible in each [`LogStream`](https://github.com/mrouffet/Edo/wiki/edo_debug.hpp#logstream) to control whether or not a log with this channel should be output.\
Example:
```cpp
// Create and register LogStream.
edo::ConsoleLogStream& cslStream  = edo::Debug::logger->CreateLogStream<edo::ConsoleLogStream>();

// Disable 'MyAPI/MyChannel1' LogChannel for this stream.
cslStream.channelFiler.SetChannelEnabled(L"MyAPI/MyChannel1", false);

// Enable 'MyAPI/MyChannel2' LogChannel for this stream.
cslStream.channelFiler.SetChannelEnabled(L"MyAPI/MyChannel2", true);
```


# LogStream

# Macros
Helper C++ Macros are provided for user-friendly logging.\
See [unit test](https://github.com/mrouffet/Edo/blob/main/Tests/UnitTests/Debug/LoggerTests.cpp) for more examples.

## EDO_LOG
The _EDO_LOG_ macro is used to log **anything** with an optional level, channel and details:
```cpp
EDO_LOG(_str, _lvl = Normal, _channel = Default, _details = "");
```
Examples:
```cpp
EDO_LOG("Hello");                                                 // Log with 'Normal' level in 'Default' channel.
EDO_LOG(myInt);                                                   // Automatically convert to string using SA::ToString()
EDO_LOG("Initialization success", Info);                          // 'Info' level in 'Default' channel.
EDO_LOG("Initialization success", Info, MyAPIChannel);            // 'Info' level in 'MyAPIChannel' channel.
EDO_LOG(("Hello with params: %1 %2", myInt, myStr), Info);	 // String with parameter formatting.
EDO_LOG("Hello", Info, MyChannel, "My details");			 // Additional details.
EDO_LOG("Hello", Info, MyChannel, ("My details %1", myInt));      // Use string formatting for details.
```
```
[19:2:10][0] {Normal - Default}    main.cpp:53 - int main()
Msg:    Hello

[19:2:10][0] {Normal - Default}    main.cpp:54 - int main()
Msg:    2

[19:2:10][0] {Info - Default}      main.cpp:55 - int main()
Msg:    Initialization success

[19:2:10][0] {Info - MyAPIChannel} main.cpp:56 - int main()
Msg:    Initialization success

[19:2:10][0] {Info - Default}      main.cpp:57 - int main()
Msg:    Hello with params: 2 myString

[19:2:10][0] {Info - MyChannel}    main.cpp:58 - int main()
Msg:    Hello
Dets:   My details

[19:2:10][0] {Info - MyChannel}    main.cpp:59 - int main()
Msg:    Hello
Dets:   My details 2
```

The **_str** and **_details** parameters can use [_StringFormatting_](The _EDO_LOG_ macro is used to log **anything** with an optional level, channel and details:
```cpp
EDO_LOG(_str, _lvl = Normal, _channel = Default, _details = "");
```
Examples:
```cpp
EDO_LOG("Hello");                                                // Log with 'Normal' level in 'Default' channel.
EDO_LOG(myInt);                                                  // Automatically convert to string using SA::ToString()
EDO_LOG("Initialization success", Info);                         // 'Info' level in 'Default' channel.
EDO_LOG("Initialization success", Info, MyAPIChannel);           // 'Info' level in 'MyAPIChannel' channel.
EDO_LOG(("Hello with params: %1 %2", myInt, myStr), Info);	 // String with parameter formatting.
EDO_LOG("Hello", Info, MyChannel, "My details");		 // Additional details.
EDO_LOG("Hello", Info, MyChannel, ("My details %1", myInt));     // Use string formatting for details.
```
```
[19:2:10][0] {Normal - Default}    main.cpp:53 - int main()
Msg:    Hello

[19:2:10][0] {Normal - Default}    main.cpp:54 - int main()
Msg:    2

[19:2:10][0] {Info - Default}      main.cpp:55 - int main()
Msg:    Initialization success

[19:2:10][0] {Info - MyAPIChannel} main.cpp:56 - int main()
Msg:    Initialization success

[19:2:10][0] {Info - Default}      main.cpp:57 - int main()
Msg:    Hello with params: 2 myString

[19:2:10][0] {Info - MyChannel}    main.cpp:58 - int main()
Msg:    Hello
Dets:   My details

[19:2:10][0] {Info - MyChannel}    main.cpp:59 - int main()
Msg:    Hello
Dets:   My details 2
```

The **_str** and **_details** parameters can use [_StringFormatting_](https://github.com/mrouffet/Edo/wiki/edo_debug.hpp#string-formatting)

## EDO_WARN
The _EDO_WARN_ macro is used to conditionally (on **false** predicate) log a **warning** in an optional channel with details.\
The predicate as a string is automatically logged:
```cpp
EDO_WARN(_predicate, _channel = Default, _details = "", _postCmd);
```
Examples:
```cpp
EDO_WARN(myInt == 1);                                          // Log "'myValue == 1' evaluated to false" if myValue != 1
                                                              // with 'Warning' level in 'Default' channel.

EDO_WARN(myInt == 1, MyAPIChannel);                            // Optional 'MyAPIChannel' channel.
EDO_WARN(myInt == 1, MyAPIChannel, "My details");              // Additional details (formatting possible).
EDO_WARN(myInt == 1, MyAPIChannel, ("myInt == %1", myInt));    // Use string formatting for details.
```
```
[19:3:9][0] {Warning - Default}    main.cpp:53 - int main()
Msg:    { myInt == 1 }  evaluated to false!

[19:3:9][0] {Warning - MyAPIChannel}       main.cpp:56 - int main()
Msg:    { myInt == 1 }  evaluated to false!

[19:3:9][0] {Warning - MyAPIChannel}       main.cpp:57 - int main()
Msg:    { myInt == 1 }  evaluated to false!
Dets:   My details

[19:3:9][0] {Warning - MyAPIChannel}       main.cpp:58 - int main()
Msg:    { myInt == 1 }  evaluated to false!
Dets:   myInt == 2
```

The **_details** parameter can use [_StringFormatting_](https://github.com/mrouffet/Edo/wiki/edo_debug.hpp#string-formatting)

An optional **post-log command** can be added, usually to easily add a return value, and will be used **only** on **false** predicate:
```cpp
EDO_WARN(myInt == 1, MyAPIChannel, ("myInt == %1", myInt), return -1);

// Same as

#if EDO_DEBUG

if(myInt != -1)
{
    EDO_LOG("{ " EDO_STR(myInt) " == 1 } evaluated to false!", Warning, MyAPIChannel, ("myInt == %1", myInt));
    return -1;
}

#endif
```
**Any instruction** can be used as a post command, such as `return`, `continue`, `break`, or any custom code.

## EDO_ERROR
The _EDO_ERROR_ macro is used to conditionally (on **false** predicate) log an **error** in an optional channel with details.\
The predicate as a string is automatically logged:
```cpp
EDO_ERROR(_predicate, _channel = Default, _details = "", _postCmd);
```
Examples:
```cpp
EDO_ERROR(myInt == 1);                                          // Log "'myValue == 1' evaluated to false" if myValue != 1
                                                               // with 'Error' level in 'Default' channel.

EDO_ERROR(myInt == 1, MyAPIChannel);                            // Optional 'MyAPIChannel' channel.
EDO_ERROR(myInt == 1, MyAPIChannel, "My details");              // Additional details (formatting possible).
EDO_ERROR(myInt == 1, MyAPIChannel, ("myInt == %1", myInt));    // Use string formatting for details.
```
```
[19:4:38][0] {Error - Default}     main.cpp:53 - int main()
Msg:    { myInt == 1 }  evaluated to false!

[19:4:38][0] {Error - MyAPIChannel}        main.cpp:56 - int main()
Msg:    { myInt == 1 }  evaluated to false!

[19:4:38][0] {Error - MyAPIChannel}        main.cpp:57 - int main()
Msg:    { myInt == 1 }  evaluated to false!
Dets:   My details

[19:4:38][0] {Error - MyAPIChannel}        main.cpp:58 - int main()
Msg:    { myInt == 1 }  evaluated to false!
Dets:   myInt == 2
```

The **_details** parameter can use [_StringFormatting_](https://github.com/mrouffet/Edo/wiki/edo_debug.hpp#string-formatting)

An optional **post-log command** can be added, usually to easily add a return value, and will be used **only** on **false** predicate:
```cpp
EDO_ERROR(myInt == 1, MyAPIChannel, ("myInt == %1", myInt), return -1);

// Same as

#if EDO_DEBUG

if(myInt != -1)
{
    EDO_LOG("{ " EDO_STR(myInt) " == 1 } evaluated to false!", Error, MyAPIChannel, ("myInt == %1", myInt));
    return -1;
}

#endif
```
**Any instruction** can be used as a post command, such as `return`, `continue`, `break`, or any custom code.

## EDO_ASSERT
The _EDO_ASSERT_ macro is used to conditionally (on **false** predicate) **assert** and throw a log in an optional channel with details.\
The predicate as a string is automatically logged:
```cpp
EDO_ASSERT(_predicate, _channel = Default, _details = "", _postCmd);
```
Examples:
```cpp
EDO_ASSERT(myInt == 1);                                        // Assert and throw log "'myValue == 1' evaluated to false" if myValue != 1
                                                               // with 'AssertFailure' level in 'Default' channel.

EDO_ASSERT(myInt == 1, MyAPIChannel);                            // Optional 'MyAPIChannel' channel.
EDO_ASSERT(myInt == 1, MyAPIChannel, "My details");              // Additional details (formatting possible).
EDO_ASSERT(myInt == 1, MyAPIChannel, ("myInt == %1", myInt));    // Use string formatting for details.
```
```
[19:4:38][0] {AssertFailure - Default}     main.cpp:53 - int main()
Msg:    { myInt == 1 }  evaluated to false!

[19:4:38][0] {AssertFailure - MyAPIChannel}        main.cpp:56 - int main()
Msg:    { myInt == 1 }  evaluated to false!

[19:4:38][0] {AssertFailure - MyAPIChannel}        main.cpp:57 - int main()
Msg:    { myInt == 1 }  evaluated to false!
Dets:   My details

[19:4:38][0] {AssertFailure - MyAPIChannel}        main.cpp:58 - int main()
Msg:    { myInt == 1 }  evaluated to false!
Dets:   myInt == 2
```

The **_details** parameter can use [_StringFormatting_](https://github.com/mrouffet/Edo/wiki/edo_debug.hpp#string-formatting)

An optional **post-log command** can be added, usually to easily add a return value, and will be used **only** on **false** predicate:
```cpp
EDO_ASSERT(myInt == 1, MyAPIChannel, ("myInt == %1", myInt), return -1);

// Same as

#if EDO_DEBUG

if(myInt != -1)
{
    EDO_ASSERT("{ " EDO_STR(myInt) " == 1 } evaluated to false!", AssertFailure, MyAPIChannel, ("myInt == %1", myInt));
    return -1;
}

#endif
```
**Any instruction** can be used as a post command, such as `return`, `continue`, `break`, or any custom code.

## EDO_THROW

## EDO_LOG_END_OF_FRAME
The _EDO_LOG_END_OF_FRAME_ macro is used to increment the frame number tracked by the logger, which is then output during logging.\
The frame number loops in the range [0;9999].
```cpp
EDO_LOG_END_OF_FRAME()
```
Example:
```cpp
while(bIsRunning)
{
    EDO_LOG("Hello");

    EDO_LOG_END_OF_FRAME()
}
```
```
[9:38:7][0] {Normal - Default}     main.cpp:59 - int main()
Msg:    Hello

[9:38:7][1] {Normal - Default}     main.cpp:59 - int main()
Msg:    Hello

[9:38:7][2] {Normal - Default}     main.cpp:59 - int main()
Msg:    Hello
...
```

# Strings
## ToString
## ToWString
## String Formatting