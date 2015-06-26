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

    std::string toString() {
        return "<Point(" + std::to_string(x) + ", " + std::to_string(y) + ")>";
    }
};
``` 

All of its component can be converted to Lua C functions.

```c++
lua_CFunction ctor     = luwra::wrap_constructor<Point, double, double>;
lua_CFunction scale    = luwra::wrap_method<Point, void(double), &Point::scale>;
lua_CFunction to_str   = luwra::wrap_method<Point, std::string(), &Point::toString>;
lua_CFunction access_x = luwra::wrap_field<Point, double, &Point::x>;
lua_CFunction access_y = luwra::wrap_field<Point, double, &Point::y>;
```

Next, you need to register its meta table and constructor. Luwra takes care of generating a garbage-collection hook. The garbage collector deletes instances which have been instantiated using the constructor or the `Value<T&>` specialization. Instances which have been created using the `Value<T*>` specialization inherit their C++ life-span.

```c++
// Register the meta table
luwra::register_user_type<Point>(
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

// Register constructor
luwra::register_global(lua, "Point", ctor);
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

## Methods operating on qualified types
Assuming you would like to wrap the following methods which expect `this` to point to a qualified class instance.

```c++
R T::method_c(A...) const;
R T::method_v(A...) volatile;
R T::method_cv(A...) const volatile;
```

Instead of applying those qualifiers to the method signature, they are applied to the class.

```c++
lua_CFunction lua_method_c = luwra::wrap_method<const T, R(A...), &T::method_c>;
lua_CFunction lua_method_v = luwra::wrap_method<volatile T, R(A...), &T::method_v>;
lua_CFunction lua_method_cv = luwra::wrap_method<const volatile T, R(A...), &T::method_cv>;
```