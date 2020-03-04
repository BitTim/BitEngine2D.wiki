# Game Class
The Game Class contains all the base functions that have to be accessible in the main.cc file.

## Members:
* `Game::renderer` The SDL_Renderer, which is utilized in other Modules
* `Game::event`    The last polled SDL_Event, which is utilized in other Modules

## Functions:

#### `void Game::init(std::string title, int x, int y, int w, int h, bool fullscreen)`

The `init()` function handles the initalization of the Engine.
#### Parameters:
* `title`     The title of the created window for the game
* `x`         The x position where the window gets initialized to. Usually `SDL_WINDOWPOS_UNDEFINED`
* `y`         The y position where the window gets initialized to. Usually `SDL_WINDOWPOS_UNDEFINED`
* `w`         The width of the created window. If `fullscreen` flag is set, this is the horizontal screen resolution
* `h`         The height of the created window. If `fullscreen` flag is set, this is the vertical screen resolution
* `fullscreen` Determines if the game should run in fullscreen or windowed mode.

#### `void Game::handleEvents()`

The `handleEvents()` polls events and stores them in `Game::event`

#### `void Game::update()`

The `update()` function updates every object and handles changes each frame.

#### `void Game::render()`

The `render()` function draws the current frame into the window.

#### `void Game::terminate()`

The `terminate()` functions frees up memory and quits SDL