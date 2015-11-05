Luwra also provides a convenient way to wrap custom user types. So far wrapping for constructors, methods and property accessors is supported aswell as adding metatables to the registery which capture the functionality of the given user data.

Assuming you have a class you want to wrap:

```c++
struct Point {
    double x, y;

    Point(double x, double y):
        x(x), y(y)
    {
        std::cout << "Construct Point(" << x << ", " << y << ")" << std::endl;
    }

    ~Point() {
        std::cout << "Destruct Point(" << x << ", " << y << ")" << std::endl;
    }

    void scale(double f) {
        x *= f;
        y *= f;
    }

    std::string __tostring() {
        return "<Point(" + std::to_string(x) + ", " + std::to_string(y) + ")>";
    }
};
``` 

All of its components can be converted to Lua C functions.

```c++
lua_CFunction ctor     = LUWRA_WRAP_CONSTRUCTOR(Point, double, double);
lua_CFunction scale    = LUWRA_WRAP(Point::scale);
lua_CFunction to_str   = LUWRA_WRAP(Point::__tostring);
lua_CFunction access_x = LUWRA_WRAP(Point::x);
lua_CFunction access_y = LUWRA_WRAP(Point::y);
```

Next, you need to register its metatable and constructor. Luwra takes care of generating a garbage-collection hook. The garbage collector deletes instances which have been instantiated using the constructor or the `Value<T&>` specialization. Instances which have been created using the `Value<T*>` specialization inherit their C++ life-span.

```c++
// Register the metatable
luwra::registerUserType<Point(double, double)>(
    lua,

    // Constructor name
    "Point",

    // Methods need to be declared here
    {
        LUWRA_MEMBER(Point, scale),
        LUWRA_MEMBER(Point, x),
        LUWRA_MEMBER(Point, y)
    },

    // Meta methods may be registered aswell
    {
        LUWRA_MEMBER(Point, __tostring)
    }
);

// The above is equivalent to this
luwra::registerUserType<Point>(
    lua,

    // Methods need to be declared here
    {
        {"scale", scale},
        {"x",     access_x},
        {"y",     access_y}
    },

    // Meta methods may be registered aswell
    {
        {"__tostring", to_str}
    }
);

luwra::setGlobal(lua, "Point", ctor);
```

Finally, use your newly created user type in Lua.

```lua
-- Instantiate 'Point'
local point = Point(13, 37)

-- Invoke 'scale' method
point:scale(1.5)

-- Convert to string via '__tostring' meta method
print(point)

-- Read properties 'x' and 'y'
print(point:x(), point:y())

-- Set property 'x'
point:x(4.2)
```

This is the [complete example](https://github.com/vapourismo/luwra/blob/master/examples/usertypes.cpp).