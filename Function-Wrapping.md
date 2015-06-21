One of Luwra's core features is function wrapping. It allows you to turn a function into a C function which can be used by Lua. All you need is its signature and a pointer to it.

```c++
// Assuming your function looks something like this
int my_function(const char* a, int b) {
    // ...
}

// Convert to lua_CFunction
lua_CFunction cfun = luwra::wrap_function<int(const char*, int), my_function>;

// Do something with it, for example set it as a Lua global function
luwra::push(lua, cfun);
lua_setglobal(lua, "my_function");
```

Check out this [complete example](https://github.com/vapourismo/luwra/blob/master/examples/functions.cpp).