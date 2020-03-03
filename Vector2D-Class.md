# Vector2D Class
This Module is a definition of a 2D Vector. The `<<` operator is overloaded for easier output of a vector.
## Members:
* `x` X component of the vector
* `y` Y component of the vector

## Functions:
#### `Vector2D::Vecror2D();`
#### `Vector2D::Vector2D(const float x, const float y);`

This function constructs the Vector2D class. If `x` and `y` are passed, the Vector2D will initialize with the specified values. Else it will default to `0`.
#### Parameters:
* `x` X component of the vector
* `y` Y component of the vector

#### `Vector2D& Vector2D::set(const float x, const float y);`

This function sets the components of the vector accordingly.
#### Parameters:
* `x` X component of the vector
* `y` Y component of the vector

#### `Vector2D& Vector2D::zero()`

This function sets the components of the vector to `0`

#### `Vector2D& Vector2D::scale(const float& scalar);`

This function scales the vector by multiplying all components with `scalar`
#### Parameters:
* `scalar` The amount to scale by.

#### `Vector2D& Vector2D::add(const Vector2D& vec);`

This function adds another vector to the current one. This function can also be called by `+` and `+=`
#### Parameters:
* `vec` The vector to be added.

#### `Vector2D& Vector2D::sub(const Vector2D& vec);`

This function subtracts another vector from the current one. This function can also be called by `-` and `-=`
#### Parameters:
* `vec` The vector to subtract with.

#### `Vector2D& Vector2D::mul(const Vector2D& vec);`

This function multiplies another vector to the current one. This function can also be called by `*` and `*=`
#### Parameters:
* `vec` The vector to be multiplied.

#### `Vector2D& Vector2D::div(const Vector2D& vec);`

This function divides another vector from the current one. This function can also be called by `/` and `/=`
#### Parameters:
* `vec` The vector to divide with.