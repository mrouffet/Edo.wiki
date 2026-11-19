## Event
Create an **event** of type *Event<R(Args...)>* with *R* as **return type** and _Args..._ as **argument types**:
```cpp
Event<void(int)> ev;
```
Then **subscribe**/**unsubscribe** functions to the event:
```cpp
struct MyStruct
{
    void Bar(int _i);
    static void Foo(int _i);
};

// Static function.
ev += &MyStruct::Foo;

// Member function.
MyStruct mem;
ev.Add(&mem, &MyStruct::Bar);

// Lambda function.
auto lambda = [](int _i) {};
ev += lambda;

// Unsubscribe.
ev.Remove(&mem, &MyStruct::Bar);
ev -= lambda;
```
To **raise** the event, simply use the *operator()* or the *Execute* method:
```cpp
ev(5);
ev.Execute(6);
```
For event with **return values**, you can pass a _std::vector<R>_ to get the output results:
```cpp
Event<float(int)> rev;
std::vector<float> results;
rev.Execute(results, 7);
```
For more examples, see [Event Unit Tests](https://github.com/mrouffet/Edo/blob/main/Tests/UnitTests/Event/EventTests.cpp).


## OwnedEvent
**OwnedEvent** is a specialized event type that can only be **raised** by a **owner class**.\
Create your **owned-event** of type *OwnedEvent<OwnerT, R(Args...)>* with *OwnerT* as **owner class type**, *R* as **return type** and _Args..._ as **argument types**:
```cpp
class MyClass
{
public:
    OwnedEvent<MyClass, void(int)> ev;

    void Do(int _param)
    {
        // Only accessible through MyClass.
        ev.Execute(_param);
    }
}

MyClass mClass;

mClass.ev += &MyStruct::Foo;
mClass.ev -= &MyStruct::Foo;

// Not accessible outside of MyClass.
// mClass.ev(4);
```
For more examples, see [OwnedEvent Unit Tests](https://github.com/mrouffet/Edo/blob/main/Tests/UnitTests/Event/OwnedEventTests.cpp).


## Function
_Function_ is used to easliy store a pointer to function.
Create a **function** of type *Function<R(Args...)>* with *R* as **return type** and _Args..._ as **argument types**:
```cpp
Function<void(int)> func;
```
Then **assign** a function:
```cpp
struct MyStruct
{
    void Bar(int _i);
    static void Foo(int _i);
};

// Static function.
func = &MyStruct::Foo;

// Member function.
MyStruct mem;
func.Set(&mem, &MyStruct::Bar);

// Lambda function.
auto lambda = [](int _i) {};
func = lambda;

// Clear.
func.Clear();
func = nullptr;
```
To **raise** the function, simply use the *operator()* or the *Execute* method:
```cpp
func(5);
func.Execute(6);
```
For function with return types, the value is normally returned:
```cpp
Function<float(int)> rfunc;
float result = rfunc.Execute(7);
```
For more examples, see [Function Unit Tests](https://github.com/mrouffet/Edo/blob/main/Tests/UnitTests/Event/FunctionTests.cpp).


## PackedFunction
PackedFunction is used to easliy store a pointer to function with **packed** arguments.
Create your **packed function** of type *PackedFunction<R(Args...)>* with *R* as **return type** and _Args..._ as **argument types**:
```cpp
PackedFunction<void(int)> pfunc;
```
Then **assign** a function:
```cpp
struct MyStruct
{
    void Bar(int _i);
    static void Foo(int _i);
};

// Static function.
pfunc.Set(&MyStruct::Foo, 5);

// Member function.
MyStruct mem;
pfunc.Set(&mem, &MyStruct::Bar, 5);

// Lambda function.
auto lambda = [](int _i) {};
pfunc.Set(lambda, 5);

// Clear.
pfunc.Clear();
pfunc = nullptr;
```
To **raise** the packed function, simply use the *operator()* or the *Execute* method:
```cpp
pfunc();
pfunc.Execute();
```
For function with return types, the value is normally returned:
```cpp
PackedFunction<float(int)> rpfunc;
float result = rpfunc.Execute();
```
For more examples, see [Packed Unit Tests](https://github.com/mrouffet/Edo/blob/main/Tests/UnitTests/Event/PackedFunctionTests.cpp).