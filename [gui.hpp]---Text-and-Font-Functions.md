## All Universal-Core Text functions are listed here.

## Clear the TextBuffer.
```cpp
void Gui::clearTextBufs(void);
```
## Draw a string.
```cpp
/*
 *    float x: The X Position of the Text.
 *    float y: The Y Position of the Text.
 *    float size: The Text size of the Text.
 *    u32 color: The Text Color. example: C2D_Color32(255, 255, 255, 255) [White]
 *    std::string Text: The Text which should be drawn.
 *    int maxWidth: The max Width of the Text. (Optional!)
 *    int maxHeight: The max Height of the Text.(Optional!)
 *    C2D_Font fnt: The C2D_Font variable. (Optional!)
*/

void Gui::DrawString(float x, float y, float size, u32 color, std::string Text, int maxWidth = 0, int maxHeight = 0, C2D_Font fnt = nullptr);
```

## Draw a centered string.
```cpp
/*
 *    float x: The X Offset from the Center. (200 on Top, 160 on Bottom.)
 *    float y: The Y Position of the Text.
 *    float size: The Text size of the Text.
 *    u32 color: The Text Color. example: C2D_Color32(255, 255, 255, 255) [White]
 *    std::string Text: The Text which should be drawn.
 *    int maxWidth: The max Width of the Text. (Optional!)
 *    int maxHeight: The max Height of the Text.(Optional!)
 *    C2D_Font fnt: The C2D_Font variable. (Optional!)
*/

void Gui::DrawStringCentered(float x, float y, float size, u32 color, std::string Text, int maxWidth = 0, int maxHeight = 0, C2D_Font fnt = nullptr);
```

## Return the String Width.
```cpp
/*
 *    float size: The size of the Text.
 *    std::string Text: The Text.
 *    C2D_Font fnt: The C2D_Font variable. (Optional!)
*/

float Gui::GetStringWidth(float size, std::string Text, C2D_Font fnt = nullptr);
```

## Return the String Height.
```cpp
/*
 *    float size: The size of the Text.
 *    std::string Text: The Text.
 *    C2D_Font fnt: The C2D_Font variable. (Optional!)
*/

float Gui::GetStringHeight(float size, std::string Text, C2D_Font fnt = nullptr);
```

## Get String Width & Height / size.
```cpp
/*
 *    float size: Text size.
 *    float width: Pointer to the width.
 *    float height: Pointer to the Height.
 *    std::string Text: The Text.
 *    C2D_Font fnt: The C2D_Font variable. (Optional!)
*/

void Gui::GetStringSize(float size, float *width, float *height, std::string Text, C2D_Font fnt = nullptr);
```

## Load a .bcfnt (font) file.
```cpp
/*
 *   C2D_Font &fnt: The reference to the C2D_Font variable.
 *   const char* Path: The path to the font.
 *   Always returns 0 right now and does not load if font is not found.
*/
Result Gui::loadFont(C2D_Font &fnt, const char* Path);
```

## Unload a loaded font.
```cpp
/*
 *    C2D_Font &fnt: The reference to the C2D_Font variable.
 *    Always returns 0 right now and does not unload, if the C2D_Font variable is nullptr.
*/
Result Gui::unloadFont(C2D_Font &fnt);
```