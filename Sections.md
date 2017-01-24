Sections must be specified in the [settings](https://github.com/kaladivo/simple-cms/wiki/Settings). There are three types of sections:
* `list` - Displays a list of subsections defined in the `subsections`. New elements can´t be added by the user.
* `addableList` - Displays a list of object in database. User can add a new one. `model` must be specified. This type can be for example used when managing posts.
*  `model` - Displays fields. Lets user modify document in the database.

Every section can be configured by specifying following fields:

name | type | description | required
--- | --- | --- | ---
title | string | title of the section | yes
type | string | specify section´s model. `addableList`, `list`, `model`| yes
description | string | description that will be displayed on the section´s page | no

## List
To make the section of the type `list` specify `type: "list"` int the section's object.

List can be configured by specifying following fields: 

name | type | description | required
--- | --- | --- | ---
subSections | object | Subsections that will be displayed in the list (order will be preserved) | yes

Only the subSections name will be displayed. 

## Addable list
To make the section of the type `addableList` specify `type: "addableList"` in the section´s object. 

Addable list can be configured by specifying following fields: 

name | type | description | required
--- | --- | --- | ---
model | object | Model that will be hold by the addable list | yes
order | string | List will be sorted by this model´s field | no
previewFields | string array | Fields that will be displayed in the list preview | yes

