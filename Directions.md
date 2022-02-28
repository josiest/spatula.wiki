Concepts and tools for working with spatial directions.

# Overview

- [How to work with directions](#How-to-work-with-directions)
- [Reference](#Reference)

# How to work with directions

A direction, in layman's terms, is a concept that tells us how to turn our faces
or our bodies. In mathematical terms, we can say that a direction conceptually
corresponds to a finite set of unit vectors. When we try to model this in C++,
we should consider that different libraries use different types to describe
mathematical vectors, but we still want a way to uniformly refer to a direction.
Spatula's solution is to use enums to define a direction, which can then be
converted into vector type:

```cpp
auto north = sp::direction_as<glm::ivec2>(sp::cardinal::north);
```

In the example above, the variable `north` is assigned a `glm::ivec2` unit
vector with the value `(0, 1)`. The function
[`sp::direction_as`](#Vector-direction_asdir) takes an direction enum, in this
case with the type
[`sp::cardinal::direction_name`](#enum-spcardinaldirectionname), and gives back
a unit-vector with the specified type, that corresponds to the direction we gave
it.

The [`sp::direction_as`](#Vector-direction_asdir) function is designed to
provide users with the flexibility of choosing their own vector type, and even
[defining conversion functions](#struct-spenumtovector) for their own custom
direction types.

# Reference

- [ranged enums](#ranged-enums)
  - [`concept sp::ranged_enum`](#concept-spranged_enum)
  - [`struct sp::enum_size`](#struct-spenum_size)
  - [alias `sp::enum_size_v`](#alias-spenum_size_v)
- [defined directions](#defined-directions)
  - [`enum sp::cardinal::direction_name`](#enum-spcardinaldirectionname)
- [direction conversions](#direction-conversions)
  - [`Vector sp::direction_as(dir)`](#Vector-spdirection_asdir)
  - [`struct sp::enum_to_vector`](#struct-spenum_to_vector)

# ranged enums

## concept ranged_enum
An enum with sequential underlying values defined on the interval
[0, [`sp::enum_size_v<Enum>`](alias-spenum_size_v)).

### Signature
```cpp
template<class Enum>
concept ranged_enum = std::is_enum_v<Enum> and requires { Enum::size; };
```

### Requirements
- must be an enum type
- must have a `size` value

## `enum sp::cardinal::direction_name`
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