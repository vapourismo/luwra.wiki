One of Luwra's core features is function wrapping. It allows you to turn any function into a `lua_CFunction` which can be used by Lua. All parameter and return types need to have a `Value<T>` specialization. See [Stack Interaction](https://github.com/vapourismo/luwra/wiki/Stack-Interaction) for more.

```c++
// Assuming your function looks something like this
int my_function(const char* a, int b) {
    // ...
}

// Convert to lua_CFunction
lua_CFunction cfun = LUWRA_WRAP_FUNCTION(my_function);

// Do something with it, for example set it as a Lua global function
luwra::register_global(lua, "my_function", cfun);
```

Check out this [complete example](https://github.com/vapourismo/luwra/blob/master/examples/functions.cpp).