Luwra supplies a template `Value<T>` which acts as an interface between Lua and C++ in terms of values. It is easily extendable by creating a new template specialization of `Value` for your type. By default, Luwra ships with specializations for every numeric C type, `bool`, `const char*`, `std::string` and `std::tuple<...>` (push-only). It also supports reference and transformation of [user types](https://github.com/vapourismo/luwra/wiki/User-Types).

### From C++ to Lua
Each `Value<T>` must contain a `static int Push(lua_State* lua, T value)` function. The `Push` function is responsible for pushing the value onto a Lua execution stack.

Instead of invoking `Value<T>::Push(lua, value)` you should use `Push(lua, value)` which allows you to omit the type parameter. 

```c++
// Push an integer
Push(lua, 1338);

// Push a number
Push(lua, 13.37); 

// Push a boolean
Push(lua, false);

// Push a string
Push(lua, "Hello World");
```

### From Lua to C++
Every `Value<T>` specialization must also contain a `static T Read(State* lua, int index)` function, which is responsible for retrieving values from the stack. The implementation must also perform checks in order to avoid unexpected behavior.

Retrieving each value seperately can be cumbersome. Luwra provides a function `Apply` which lets you call a function using the values on the stack. `Apply` works with `std::function` objects and function pointer. It also lets you specify where to begin extracting values.

```c++
// Your function
int my_fun(int a, int b) {
    return a + b;
}

// Prepare stack
Push(lua, 13);
Push(lua, 37);

// Apply your function
int result = Apply(lua, my_fun); 

// which is equivalent to
int result = Apply(lua, 1, my_fun);

// and equivalent to
int result = Apply(lua, -2, my_fun);

// All of this is essentially syntactic sugar for
int result = my_fun(Value<int>::Read(lua, 1), Value<int>::Read(lua, 2), Value<int>::Read(lua, 3)); 
```

### Support for more types
In order to make Luwra able to handle more types, you simply have to specialize the `Value` template in a manner that it can handle.

```c++
template <>
struct Value<T> {
    static inline
    T Read(State* lua, int index) {
        return /* Retrieval magic */;
    }

    static inline
    int Push(State* lua, T value) {
        // Do push magic here
        return /* Number of values pushed */;
    } 
};
```