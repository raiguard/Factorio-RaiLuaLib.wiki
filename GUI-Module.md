_WORK IN PROGRESS_

`local gui = require('__RaiLuaLib__.lualib.gui')`

The GUI module greatly eases the process of creating and managing complex GUIs. Easily build large GUI structures using GUI templates, and automatically register handlers to specific elements.

[Click to view usage examples](https://github.com/raiguard/Factorio-RaiLuaLib/blob/master/tests/gui/control.lua)

## Functions
### gui.build(parent, [templates](#Template-format))
Creates a GUI from the given templates.
#### Parameters
- parent :: [LuaGuiElement](https://lua-api.factorio.com/latest/LuaGuiElement.html): Element that the GUI will be placed in.
- templates :: Array of _[GuiTemplate](#guitemplate)_: The templates.
#### Returns
- output :: table: The output table as defined by the templates.
- gui_filters :: table: Dictionary of conditional_event_name -> array of element id. (TODO: expound on this)

### gui.update(parent, [update_template](#Update-template-format))
Updates a GUI from the given template
#### Parameters
- parent :: _[LuaGuiElement](https://lua-api.factorio.com/latest/LuaGuiElement.html)_: Element whose children will be updated.
- template :: _[GuiUpdateTemplate](#update-template-format)_: The template.

### gui.templates:extend(data)
Extends the GUI templates table.
#### Parameters
- data :: _[GuiTemplateLibrary](#guitemplatelibrary)_: The data to add.

### gui.handlers:extend(data)
Extends the GUI handlers table.
#### Parameters
- data :: _[GuiHandlerLibrary](#guihandlerlibrary)_: The data to add.

## Concepts
### GuiTemplate
A GUI template consists of a tree of nested tables. Each table takes on the format of the LuaGuiElement you are creating, and must have all of the required fields for that element:
```LUA
{type='sprite-button', style='tool_button', sprite='utility/trash'}
```
This code would be a valid template as-is. However, just adding a single sprite button to the root GUI is... not very useful. Thus, the `children` table:
```LUA
{type='frame', style='dialog_frame', children={
  {type='sprite-button', style='tool_button', sprite='utility/trash'}
}}
```
The GUI module will add all templates contained in the `children` table as children of that element. Each child can have a children table of its own, and tables are recursively navigated in order to build the GUI:

```LUA
{type='frame', style='dialog_frame', save_as='window', children={
  {type='flow', style={vertical_align='center'}, direction='horizontal', children={
    {type='label', style='frame_title', caption='Settings},
    {type='empty-widget', style={horizontally_stretchable=true}},
    {template='close_button', handlers='close_button', save_as=true}
  }},
  {type='frame', style='window_content_frame_packed', children={
    {type='scroll-pane', style='scroll_pane_under_subheader', children={
      {type='table', save_as='content_table'}
    }}
  }}
}}
```

#### _template_ parameter
Each table in a GUI template can have a `template` parameter. This parameter points to a template in the `gui.templates` table. The contents of this template will be used as a base, onto which the contents that you provide will be applied. This lets you store oft-used elements in the `gui.templates` table, to avoid redundant code.

#### _handlers_ parameter


#### _save_as_ parameter

### GuiUpdateTemplate


### GuiTemplateLibrary


### GuiHandlerLibrary
