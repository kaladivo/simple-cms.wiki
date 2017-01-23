Sections can be specified in a config object. There are three types of sections:
* `addableList` - Displays a list of object in database. User can add a new one. `model` must be specified. This type be for example used for the posts managments.
* `list` - Displays a list of subsections defined in the `subsections`. New elements can´t be added.
*  `model` - Displays defined fields and on save modify database.

Every section can be configured by specifing following fields:

name | type | description | required
--- | --- | --- | ---
title | string | title of the section | yes
type| string | specify section´s model. `addableList`, `list`, `model`| yes
description | string | description that will be displayed on the section´s page | no

## Addable list
To make section of type `addableList` specify `type: "addableList"` in the section´s object. 

Addable list can be configured by specifing following fields: 

name | type | description | required
--- | --- | --- | ---
model | object | model that will be hold by the addable list | yes
order | string | list will be sorted by this model´s field | no
previewFields | string array | fields that will be displayed in the list preview | yes

## Model
To make section of type `model` specify `type: "addableList"`in the section´s object. 

Model list can be configured by specifing following fields: 

name | type | description | required
--- | --- | --- | ---
dbDocument | string | document name in the database | yes
fields | object | fields of this model (detailed description below) | yes

### Fields
Fields should have the following structure:

```
{
...
  fields: {
    title: {...},
    content: {...},
    thumbnail: {...}
    created: {...},
  }
}
```

The key in the object is the name of the field in the database. The value should be object with the field configuration (specified below).

**Field configuration:**

name | type | description | required
--- | --- | --- | ---
placeholder | string | will be displayed in the field input when empty | no
type | string | types of the field. Types specified here (TODO) | yes
validation | object | validation object validation described below.