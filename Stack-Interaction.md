## Stack Interaction

Luwra uses a template `Value<T>` which acts as a mediator between Lua and C++ in terms of values. It is easily extendable by creating a new template specialization of `Value`

### From C++ to Lua
`Value<T>::Push(lua_State* lua, T value)`