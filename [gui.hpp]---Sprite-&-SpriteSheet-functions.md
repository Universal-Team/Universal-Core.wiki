## All Sprite & SpriteSheet functions of Universal-Core are listed here.

## Load a .t3x spritesheet.
```cpp
/*
 *    const char* Path: Path to the SpriteSheet.
 *    C2D_SpriteSheet &sheet: Reference to the C2D_SpriteSheet variable.
 *    This always returns 0 right now. The SpriteSheet will not load, if it's not found.
*/

Result Gui::loadSheet(const char* Path, C2D_SpriteSheet &sheet);
```

## Unload a spritesheet.
```cpp
/*
 *    C2D_SpriteSheet &sheet: Reference to the C2D_SpriteSheet variable.
 *    This always returns 0 right now. The SpriteSheet will only be free'd, if it's not nullptr.
*/

Result Gui::unloadSheet(C2D_SpriteSheet &sheet);
```

## Draw a sprite from a loaded spritesheet.
```cpp
/*
 *    C2D_SpriteSheet sheet: The C2D_SpriteSheet variable.
 *    size_t imgindex: The index from the SpriteSheet.
 *    int x: The X Position where the sprite should be drawn.
 *    int y: The Y Position where the sprite should be drawn.
 *    float ScaleX: The X Scale of the sprite. (Optional!)
 *    float ScaleY: The Y Scale of the sprite. (Optional!)
 *    The sprite will only be drawn, if the spritesheet is not nullptr or not out of the index.
*/

void Gui::DrawSprite(C2D_SpriteSheet sheet, size_t imgindex, int x, int y, float ScaleX = 1, float ScaleY = 1);
```