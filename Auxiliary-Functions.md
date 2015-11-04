## Register globals
The helper function `setGlobal` allows you to register names in the global namespace. 

```c++
luwra::setGlobal(lua, "global_integer", 1337);
luwra::setGlobal(lua, "global_number", 13.37);
luwra::setGlobal(lua, "global_string", "Hello World");

// ... translates to ...

lua_pushinteger(lua, 1337);
lua_setglobal(lua, "global_integer");

lua_pushnumber(lua, 13.37);
lua_setglobal(lua, "global_number");

lua_pushstring(lua, "Hello World");
lua_setglobal(lua, "global_number");
```

## Create tables
`newTable` gives you the ability to create new tables and register fields comfortably.

```c++
luwra::newTable(
    lua,
    "my_field", "my_value",
    13, 38
);

// ... translates to ...

lua_newtable(lua);
luwra::setFields(
    lua, -1,
    "my_field", "my_value",
    13, 38
);

// .. translates to ...

lua_newtable(lua);

lua_pushstring(lua, "my_field");
lua_pushstring(lua, "my_value");
lua_rawset(lua, -3);

lua_pushinteger(lua, 13);
lua_pushinteger(lua, 38);
lua_rawset(lua, -3);
```