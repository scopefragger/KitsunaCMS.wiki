## Paramaters ##

`$nav` 
-
- Type: `Bool`
- Description : *Enables* or *disables* the [[Modual]] from the [[Navigation Bar]] in the [[CMS]]
- Inherits : from `Taxonomy.php`
- Defaults : `True`

`$fields`
-
- Type: `Array`
- Description : A constructive array that builds the [[Model]] based on the provided values
- Inherits : from `Taxonomy.php`
- Expects : Child array,  see `$fields['child']`

`$fields['child']`
-
- Type: `Array`
- Description : Child array item of `$fields`
- Inherits : from `Taxonomy.php`
- Params : `type`, `placeholder`, `label`, `rules`, `hasMany`

`$fields['child']['table']`
-
- Type: `bool`
- Description : `enables` and `diables` a field from table views
- Accepted : `true`, `false`
- Default : false ( disabled )

`$fields['child']['type']`
-
- Type: `string`
- Description : Specifys the Laravel DB Model type
- Accepted : `string`, `integer`, `increment`

`$fields['child']['label']`
-
- Type: `string`
- Description : The text provided on forms as the label

`$fields['child']['placeholder']`
-
- Type: `string`
- Description : The text provided on forms as the placeholder