Settings object should be provided when creating simple-cms instance:

```
import Cms from 'simple-cms';

let settings = {
  ...
};

let cms = Cms(settings);
```

Those settings can be specified: 

 Name | Type | Description | Required
 --- | --- | --- | ---
 siteName | string | Name of the site | yes
 adminUrl | string | Url to access the cms | no (default `admin/`)
 viewsDir | string | Directory containing views. More about views here (TODO) | yes
 db | object | Initialized monk object (more [here](https://github.com/Automattic/monk)) | yes
 sections | object (map) | Sections map (see [sections](https://github.com/kaladivo/simple-cms/wiki/Sections)) | yes
 lang | string | language code to be used. | no (default `en`)
 localesDir | string | For custom translations specify path to the locales directory. See all strings in [locales](https://github.com/kaladivo/simple-cms/tree/master/locales) folder | no
 emailAddress | string | email address to send emails from. Should contain the site's domain | yes
 siteUrl | string |  url of the site | yes 
