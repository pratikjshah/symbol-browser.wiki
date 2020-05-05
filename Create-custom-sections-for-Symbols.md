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


## Syntax of text-layer metadata

The basic format for sticker metadata is:

<pre><code>!StickerSection @<b>&lt;Section ID&gt;</b>
Properies describing this section like "title, description, etc."

!StickerSection @<b>&lt;Section ID&gt;</b>.<b>&lt;Sub Section ID&gt;</b>
Properies describing this section like "title, description, etc."
...
</code></pre>

Here are the currently supported sticker section properties (keys):

| Property | Type | | Description |
|:-------- |:---- |--|:----------- |
| `sectionId` | string | required | Section IDs look like `@Section1` or `@Section1.SubSection`. <br/>  Note that section IDs can only have letters and numbers, so avoid any special characters like semicolons, spaces, ampersands, etc. |
| `title` | string | optional | The title of the section. |
| `description` | string | optional | A longer description of the section. Only works for root-level sections (i.e. works for `@Section` but not for `@Section.SubSection`). |
| `background` | string | optional | A CSS color like `#fff`. If present, gives the entire section some extra padding, a border, and the given background color. Only works for sub-sections (e.g. `@Section.SubSection`). |
| `backgroundEach` | string | optional | Like `background`, but sets a background and pads stickers individually. |
| `hideNames` | boolean | optional | Default false. If true, hides sticker names for stickers directly in this section. |
| `links` | array | optional | An array of links to show below the section description, where each link is an object with a `title` and `url`. Only works for root sections (e.g. `@Section`). |
| `layout` | string | optional | An optional layout type for this section. Available options are `flow` for root sections and `row` for sub-sections. |