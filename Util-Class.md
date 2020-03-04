# Util Class
A module to hold different utility functions
## Functions:
#### `void Util::iSDL_SetRenderDrawTexture(SDL_Color color);`

This function is a wrapper for `SDL_SetRenderDrawColor` to use an `SDL_Color` object instead of 4 `Uint8` objects
#### Parameters:
* `color` The SDL_Color object, that holds the target color