# Asset Manager
The Asset Manager manages textures, fonts and colors. The Texture management utilizes the [Texture Manager](https://github.com/BitTim/BitEngine2D/wiki/Texture-Manager)
## Functions:
#### `void AssetManager::addTexture(std::string id, std::string path);`

This function calls `TextureManager::loadTexture(path);` to load a texture, assigns the texture to the specified id and stores the texture in a list.
#### Parameters:
* `id`   ID or Name to be assigned to the texture
* `path` Path to texture/spritesheet file

#### `SDL_Texture* AssetManager::getTexture(std::string id);`

This function retrieves a texture with its assigned ID and returns it.
#### Parameters:
* `id` ID or Name of the texture to be returned

#### `void AssetManager::addFont(std::string id, std::string path, int fontSize);`

This function loads a font, assigns it to the specified id and stores it in a list.
#### Parameters:
* `id`       ID or Name to be assigned to the font
* `path`     Path to font file
* `fontSize` Size of the font that is loaded in dp

#### `TTF_Font* AssetManager::getFont(std::string id);`

This function retrieves a font with its assigned ID and returns it.
#### Parameters:
* `id` ID or Name of the font to be returned

#### `void AssetManager::addColor(std::string id, Uint8 r, Uint8 g, Uint8 b, Uint8 a);`

This function creates a color, assigns it to the specified id and stores it in a list.
#### Parameters:
* `id` ID or Name to be assigned to the color
* `r`  Red Component of the color
* `g`  Green Component of the color
* `b`  Blue Component of the color
* `a`  Alpha Component of the color

#### `SDL_Color AssetManager::getColor(std::string id);`

This function retrieves a color with its assigned ID and returns it.
#### Parameters:
* `id` ID or Name of the color to be returned