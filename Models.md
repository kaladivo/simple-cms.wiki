Model can be configured by specifing following fields: 

name | type | description | required
--- | --- | --- | ---
dbDocument | string | document name in the database | yes
fields | object | fields of this model (detailed description below) | yes

### Fields
Fields should have the following structure:

```
var model = {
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