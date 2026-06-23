# conversions

C++ conversion callables and views for elegant point-free programming

## Example

### With this library

```cpp
for (auto element : range | views::braced_functional_cast<t>) {
    // ...
}
```

### Without this library

```cpp
for (auto element : range | std::views::transform([](auto&& a) { return t{a}; }))) {
    // ...
}
```

## Documentation

### API

#### Function objects:
- `implicitly_convert_to`
- `parenthesized_functional_cast`
- `braced_functional_cast`
- `static_cast_to`
- `start_lifetime_as`
- `convert_by_conversion_operator`

#### Views:
- `implicitly_convert_to`
- `parenthesized_functional_cast`
- `braced_functional_cast`
- `static_cast_to`
- `start_lifetime_as`
- `convert_by_conversion_operator`

### Description

#### Function objects:

##### `implicitly_convert_to`

*let `t` be the type to convert to, and `a` be the object to convert from`.*

When invoked, implicitly converts the object `a` to type `t`.

##### `parenthesized_functional_cast`

*let `t` be the type to convert to, and `a` be the object to convert from`.*

When invoked, converts the object `a` to type `t` via parenthesized functional cast, that is, returns the result of the expression:

```
t(a);
```

##### `braced_functional_cast`

*let `t` be the type to convert to, and `a` be the object to convert from`.*

When invoked, converts the object `a` to type `t` via braced functional cast, that is, returns the result of the expression:

```
t{a};
```

##### `static_cast_to`

*let `t` be the type to convert to, and `a` be the object to convert from`.*

When invoked, converts the object `a` to type `t` via `static_cast`, that is, returns the result of the expression:

```
static_cast<t>(a);
```

##### `start_lifetime_as`

*let `t` be the type to convert to, and `a` be the object to convert from`.

When invoked, converts the object `a` to type `t` via `std::start_lifetime_as`, that is, returns the result of the expression:

```
std::start_lifetime_as<t>(std::addressof(a));
```

##### `convert_by_conversion_operator`
*let `t` be the type to convert to, and `a` be the object to convert from`.

When invoked, converts the object `a` to type `t` via member conversion operator, that is, returns the result of the expression:

```
a.operator t();
```

#### Views:

##### `implicitly_convert_to`

A range adapter that produces a `transform_view` with the transformation function `implicitly_convert_to<t>`.

##### `parenthesized_functional_cast`

A range adapter that produces a `transform_view` with the transformation function `parenthesized_functional_cast<t>`.

##### `braced_functional_cast`

A range adapter that produces a `transform_view` with the transformation function `braced_functional_cast<t>`.

##### `static_cast_to`

A range adapter that produces a `transform_view` with the transformation function `static_cast_to<t>`.

##### `start_lifetime_as`

A range adapter that produces a `transform_view` with the transformation function `start_lifetime_as<t>`.

##### `convert_by_conversion_operator`

A range adapter that produces a `transform_view` with the transformation function `convert_by_conversion_operator<t>`.