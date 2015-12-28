Luwra supplies a template `Value<T>` which acts as an interface between Lua and C++ in terms of values. It is extendable by creating a new template specialization of `Value` for your type. By default, Luwra ships with specializations for every numeric C type, `bool`, `const char*`, `std::string` and `std::tuple<...>` (push-only). It also supports reference and construction of [user types](https://github.com/vapourismo/luwra/wiki/User-Types).

Have a look at these examples, if the following wall of text is too much for you.
* [Stack interaction](https://github.com/vapourismo/luwra/blob/master/examples/stack.cpp)
* [Custom types](https://github.com/vapourismo/luwra/blob/master/examples/types.cpp)

## From C++ to Lua
Each `Value<T>` must contain a `static int push(lua_State* lua, T value)` function. The `push` function is responsible for pushing the value onto a Lua execution stack.

Instead of invoking `Value<T>::push(lua, value)` you should use `push(lua, value)` which allows you to omit the type parameter. 

```c++
// Push an integer
luwra::push(lua, 1338);

// Push a number
luwra::push(lua, 13.37); 

// Push a boolean
luwra::push(lua, false);

// Push a string
luwra::push(lua, "Hello World");
```

## From Lua to C++
Every `Value<T>` specialization shall also contain a `static T read(lua_State* lua, int index)` function, which is responsible for retrieving values from the stack. The implementation must also perform type checks in order to avoid unexpected behavior.

The expression `Value<T>::read(state, index)` is exchangeable with `read<T>(state, index)` for convenience.

Retrieving each value seperately can be cumbersome. Luwra provides a function `apply` which lets you call a function using the values on the stack. `apply` works with `std::function` objects and function pointers. It also lets you specify where to begin extracting values.

```c++
// Your function
int my_fun(int a, int b) {
    return a + b;
}

// Prepare stack
luwra::push(lua, 13);
luwra::push(lua, 37);

// Apply your function
int result = luwra::apply(lua, my_fun); 

// which is equivalent to
int result = luwra::apply(lua, 1, my_fun);

// and equivalent to
int result = luwra::apply(lua, -2, my_fun);

// All of this is essentially syntactic sugar for
int result = my_fun(luwra::read<int>(lua, 1), luwra::read<int>(lua, 2)); 
```

If you would like to push the result of `my_fun` back onto the stack, use `luwra::map` instead of `luwra::apply`.

## Support for more types
In order to make Luwra able to handle more types, you simply have to specialize the `Value` template in a manner that it can handle.

```c++
template <>
struct Value<T> {
    static inline
    T read(lua_State* lua, int index) {
        return /* Retrieval magic */;
    }

    static inline
    size_t push(lua_State* lua, T value) {
        // Do push magic here
        return /* Number of values pushed */;
    } 
};
```