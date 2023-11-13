# Dialog System
This page explains how to use the dialog box system in Circles. See `static/main/scripts/dialog.js`.

## Main Functions
The main functions that you will likely use.

### `render_dialog(name)`
Locates the template with name `dialog-<name>`, copies it, and adds it to the main dialog box.

### `show_dialog()`
Makes the dialog box appear into view, and fades in the background darkness.

### `hide_dialog()`
Makes the dialog box hide from view and fades out the background darkness.

## Extra Functions
You probably won't use these, but I might as well document them here, right?

### `show_background_blur()`
Causes the background darkness to fade in.

### `hide_background_blur()`
Causes the background darkness to fade out.