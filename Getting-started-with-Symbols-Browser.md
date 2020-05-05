### Why do you need Symbol Browser?
If you are getting frustrated with the default dropdowns way of Sketch to browse your Sketch Library then symbols browser is the plugin for you.

OR

If you maintain a Design System or Sketch symbol library for your team and want to share more than just symbols you'd like to use the **Symbol Browser** which allows you to share stickers / UI Kit as a part of your Sketch Library. It's easy to get started.

You can check out the [Example Sketch library](https://sketch.cloud/s/DVnWq) or follow the instructions below:


## Steps to get started

### 1. Install any Sketch Library
You can install your own Sketch Library or use this [Example Sketch library](https://sketch.cloud/s/DVnWq). Learn more about Sketch Libraries [here](https://www.sketch.com/docs/libraries/).

### 2. Browse your Symbols (The new way!)
Symbol Browser plugin will by default show all the symbols present in each installed library. To Browse simply hit `cmd + shift + d` or  select `🔍View Design System` from the plugin menu. 

Under the hood symbol browser builds an index of thoese symbols when you run `🔍View Design System` for the first time and after that the plugin will keep track of the modifications done in the Libraries.

### 3. Add custom stickers / UI kit 
To add custom stickers **Create text layer(s) anywhere in your library file** with content in the following format to define "Sections" (categories, essentially):

<div style="margin-left:24px; padding-left: 24px;">

#### 3.1. Provide Library Name and Subtitle
```yaml
!StickerLibrary
title: My Frist Library                           # Optional
description: 'Some subtitle'                      # Optional
```
#### Custom icons
To add a custom library icon, add `@@icon` to the name of any square-size layer in your file, e.g. `My custom icon @@icon`.

#### 3.2 Define Categories
The below image shows different levels of categories and how they appear in the "Symbol Browser".
![categories](https://github.com/pratikjshah/symbol-browser/raw/master/art/define-categories.png?raw=true)

Define parent category
```yaml
!StickerSection @Section1                         # categoryId
title: First Section                              # Optional, if not provided uses categoryId
description: 'A description'                      # Optional, Supports basic HTML tags
```

Define sub category
```yaml
!StickerSection @Section1.SubSection              
title: Sub Section                                # Optional
description: 'A description'                      # Optional
```

#### 3.3 Turn any layer into a 'Sticker'
To do that append your layer with teh section ID. Section IDs look like `@Section1` or `@Section1.SubSection`, and any layer can be a sticker, be it a symbol instance, or a group, or even an entire artboard. Refer the below image to see examples.
![add stickers](https://github.com/pratikjshah/symbol-browser/raw/master/art/add-custom-stickers.png?raw=true)
</div>

## Syntax of text-layer metadata

Sample metadata:
```yaml
#Sample code for a Parent section

!StickerSection @Section
title: Parent Section
description: 'Note that this description supports basic HTML tags:<br/><b>This is Bold</b>'
links:
- title: Dummy Link
  url: http://pratikshah.website
```
```yaml
#Sample code for a Sub section

!StickerSection @Section.SubSection
title: Sub Section
description: 'Provides description for the Sub-section'
backgroundEach: '#fafafa'
layout: 'row'
```

Below are the currently supported section properties (keys):

| Property | Type | | Description |
|:-------- |:---- |--|:----------- |
| `title` | string | optional | The title of the section. <br/> *If not provided uses `sectionId` as a title.* |
| `sectionId` | string | required | Section IDs look like `@Section1` or `@Section1.SubSection`. Note that section IDs can only have letters and numbers, so avoid any special characters like semicolons, spaces, ampersands, etc. |
| `description` | string | optional | A longer description of the section and/or sub-section. |
| `background` | string | optional | Allows you to add background color to entire **sub-section**. Takes hex code color values like `#ffffff`. |
| `backgroundEach` | string | optional | Like `background`, but sets a background color to **each Symbol / Sticker**. |
| `hideNames` | boolean | optional | Default `false`. If `true`, hides symbol/sticker names and will show only image preview. |
| `links` | array | optional | An array of links to show below the section description, where each link is an object with a `title` and `url`. <br/><br/>*Only works for Parent sections (e.g. `@Section`).* |
| `layout` | string | optional | An optional layout type for **sub-sections**. <br/> Allowed values are `flow` and `row`. <br/><br/> Default layout value for sub-section is `flow` which arranges symbols in a column/vertically stacked fashion. |