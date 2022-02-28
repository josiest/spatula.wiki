# geometry/directions.hpp
Concepts and tools for working with spatial directions.

# Overview

- [How to work with directions](#How-to-work-with-directions)
- [Reference](#Reference)

# How to work with directions

# Reference

- [ranged enums](#ranged-enums)
  - [`concept sp::ranged_enum`](#concept-spranged_enum)
  - [`struct sp::enum_size`](#struct-spenum_size)
  - [alias `sp::enum_size_v`](#alias-spenum_size_v)
- [defined directions](#defined-directions)
  - [`enum sp::cardinal::direction_name`](#enum-spcardinaldirection_name)
- [direction conversions](#direction-conversions)
  - [`Vector sp::direction_as(dir)`](#Vector-spdirection_asdir)
  - [`struct sp::enum_to_vector`](#struct-spenum_to_vector)

# ranged enums

## concept ranged_enum
An enum with sequential values defined from [0, Enum::size).

### Signature
```cpp
template<class Enum>
concept ranged_enum = std::is_enum_v<Enum> and requires { Enum::size; };
```

### Requirements
- must be an enum type
- must have a `size` value

## enum cardinal::direction_name
The cardinal directions

### Members
- `cardinal::north`
- `cardinal::east`
- `cardinal::south`
- `cardinal::west`

## direction_as(dir)
Convert a direction as `ranged_enum` to a unit-vector

### Signature
```cpp
template<basic_vector2 Vector, ranged_enum Direction>
struct direction_as{
    Vector operator()(Direction dir);
};
```

### Return
A unit-vector representing the input direction

### Parameters
dir - the direction to represent

### Examples
```cpp
namespace cardinal = sp::cardinal;
sp::direction_as<SDL_Point, cardinal::direction_name> to_vector;
auto const & north = to_vector(cardinal::north);
```