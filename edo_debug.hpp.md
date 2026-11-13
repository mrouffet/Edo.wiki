# Initialization

## No Init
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

## Callback Init
Logger callback is init by default with simple console output.\
For **simple** custom logging, set the callback to your custom implementation:
```cpp
void MyCustomLogCallback(edo::Log _log);

edo::Debug::logCB = MyCustomLogCallback;
```

## Logger Fast Init
For **advanced** logging with fast init, simply use:
```cpp
edo::Debug::InitDefaultLogger(); // Single-thread (thread-unsafe) logger.

// OR

edo::Debug::InitDefaultLoggerThread(); // Multi-thread (safe) logger.
```
This will enable by default **console colors** and **file** logging.

## Logger Full Init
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





# Macros

## EDO_LOG

## EDO_WARN

## EDO_ERROR

## EDO_ASSERT

## EDO_THROW