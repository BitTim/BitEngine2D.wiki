# Texture Manager
This is a module to manage textures.
## Functions:
#### `SDL_Texture* TextureManager::loadTexture(std::string path);`

This function returns a pointer to an SDL_Texture loaded from the specified file.
#### Parameters:
* `path` Path to the texture file to be loaded. Relative to the root directory of the engine.

#### `void TextureManager::draw(SDL_Texture* tex, SDL_Rect src, SDL_Rect dst, SDL_RendererFlip flip);`

This function draws a specified texture into the window at a specified location.
#### Parameters:
* `tex`  The texture that will be drawn
* `src`  A Rectangle object that specifies the region of the source Texture to be rendered
* `dst`  A Rectangle object that specifies the region of the window where the texture will be rendered to
* `flip` A Flag that specifies if the texture should be flipped. Valid values: `SDL_FLIP_NONE`, `SDL_FLIP_HORIZONTAL`, `SDL_FLIP_VERTICAL`