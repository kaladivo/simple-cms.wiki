Field type can be set in the field's configuration object (more about configuring fields [here](https://github.com/kaladivo/simple-cms/wiki/Models#field-configuration)).

## List of possible field types:

name | description
--- | ---
text | simple input field
editor | html text editor
image | image uploader, will save to the database the path to the saved file
file | file uploader, will save to the database the path to the saved file
select | lets user select multiple options from the list (configuration below)
date | date picker

### select
Type `select` can be further configured. 

option | type | description | required
--- | --- | --- | ---
values | object | object with values to let user select from. If array is provided the value itself is stored in the database. If map is provided the key is stored to the database and the value is displayed to the user
multiple | boolean | wether to let user select multiple variants | false

# Custom fields
Custom fields are not implemented yet. They will be implemented in the future.
