Welcome to the conversions wiki!

# About

This library implements all conversions as functions/callables allowing for direct use, eliminating redundant lambdas for elegant point-free-style programming.

# Example

Without this library:
```cpp
range | std::views::transform([](auto&& a) { return t{a}; }));
```

With this library:
```cpp
range | std::views::transform(braced_functional_cast<t>));
```

# Documentation

## API

- `implicitly_convert_to`
- `parenthesized_functional_cast`
- `braced_functional_cast`
- `static_cast_to`
- `start_lifetime_as`
- `convert_by_conversion_operator`

## Description

#### `implicitly_convert_to`

*let `t` be the type to convert to, and `a` be the object to convert from`.*

When invoked, implicitly converts the object `a` to type `t`.

#### `parenthesized_functional_cast`

*let `t` be the type to convert to, and `a` be the object to convert from`.*

When invoked, converts the object `a` to type `t` via parenthesized functional cast, that is, returns the result of the expression:

```
t(a);
```

#### `braced_functional_cast`

*let `t` be the type to convert to, and `a` be the object to convert from`.*

When invoked, converts the object `a` to type `t` via braced functional cast, that is, returns the result of the expression:

```
t{a};
```

#### `static_cast_to`

*let `t` be the type to convert to, and `a` be the object to convert from`.*

When invoked, converts the object `a` to type `t` via `static_cast`, that is, returns the result of the expression:

```
static_cast<t>(a);
```

#### `start_lifetime_as`

*let `t` be the type to convert to, and `a` be the object to convert from`.

When invoked, converts the object `a` to type `t` via `std::start_lifetime_as`, that is, returns the result of the expression:

```
std::start_lifetime_as<t>(std::addressof(a));
```

#### `convert_by_conversion_operator`
*let `t` be the type to convert to, and `a` be the object to convert from`.

When invoked, converts the object `a` to type `t` via member conversion operator, that is, returns the result of the expression:

```
a.operator t();
```
