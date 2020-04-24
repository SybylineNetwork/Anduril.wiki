# IScriptGui
This object contains the rendering functions you will use in guis. It is bound to the global variable `gui`.

## Gui functions
`void gui_exit()` Closes this gui and resumes gameplay.
`void gui_close()` Closes this gui and displays the parent gui.
`void gui_display(IMCResource location)` Displays a child gui.
`void gui_display(IMCResource location,Object data)` Displays a child gui with the given data.
`void gui_clickSound()` Plays the clicking sound.

## Drawing functions
### Background
`void draw_gradientBackground()` Draws the dark gray background many vanilla screens have.
`void draw_gradientBackground(int color)` Draws a background of the given color.
### Primitives
`void draw_lineHorizontal(int i1, int i2, int i3, int i4)`
`void draw_lineVertical(int i1, int i2, int i3, int i4)`
`void draw_point(int x, int y, int color)`
`void draw_pointLarge(int x, int y, int color)`
`void draw_circleHollow(int x, int y, int color)`
`void draw_circle(int x, int y, int color)`
### Quads
`void draw_gradientFill(int i1, int i2, int i3, int i4, int i5, int i6);
`void draw_blitStretch(int x, int y, int w, int h, float u, float v, float s, float t);
`void draw_blitStretch(int x, int y, int w, int h, float u, float v, float s, float t, float texW, float texH);
`void draw_blit(int i1, int i2, int i3, int i4, int i5, int i6);
`void draw_blankBackground();
`void draw_blankBackground(int x, int y, int w, int h);