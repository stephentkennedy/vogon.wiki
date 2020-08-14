# Clerk: Manages the data
Vogon, when run with a database, is designed so you can put anything but the most specialized data into two tables.

These tables are `data` and `data_meta`.

### Data has the following structure
`data_id`
The primary key, an auto-incrementing int(11) field. You can expand this if your project needs, but in my experience 11 is plenty for any application except long term storage of traffic data.

`data_name`
A (tiny)text field that is what it says

`data_slug`
A text field that is the address of the data if the data is route navigable.

`data_content`
a longtext field that should be the data in question, be that a file location, html content, or base64 encoded binary data.

`data_type`
A secondary index varchar(25) field. Varchar to compromise the readability of text with the ability to index by it. This should be a short piece of text that describes the kind of data, for example "text", "html", "audio", ect.

`data_parent`
Int(11), possible foreign key, The id of the parent data, if there is any

`data_status`
Varchar(25) Status if there is any, for example "draft", "published", "to-delete"

`create_date`
datetime When the entry was added to the table. The Schema should update this automatically.

`last_edit`
datetime when the entry was last updated. The Schema should update this automatically.

`user_key`
Int(11) The id of the user that created, or owns, this data.

### Data_meta has the following structure

`data_meta_id`
Primary key, auto increment, int(11)

`data_id`
int(11), the id of the data this entry is connected with

`data_meta_name`
(tiny)text the name of this kind of meta data ("year", "author", "comment", "isbn", ect.)

`data_meta_content`
text, the value of this meta data.

## Clerk Itself
Navigating those two tables should be most of the database queries a developer will write while working with vogon, but the default database class `thumb` is barebones and requires developers to fully write their own database queries every time. Clerk is a compromise to abstract the most common database queries and speed up development.

Because of the level of abstraction and the purpose, it is one of the longest and most complex documents in the vogon framework. It also needs improved documentation within the class file itself.

### Class Variables
**Clerk has four private variables:** `params`, `where`, `sql`, and `debug`

`params` is an array used by the various functions to build out prepared parameters for a query

`where` is an array used to construct the full where statement of a query

`sql` is the string where the constructed query is stored in whatever state is in currently.

`debug` is a bool that when set to true will add debug output to various functions

**Clerk has three public variables:** `db`, `total_count`, and `record`

`db` is the database object `clerk` will use to actually make queries. It is publicly accessible so that developers can change database modes, connections, ect. as needed.

`total_count` this is the number of results of the most recent query if a limit had not been applied, this is useful for pagenation building.

`record` which is currently unused and may be removed in future updates to the class file.

### `__construct($db = false)`
The magic function called when the class is instantiated. It takes an optional database object as a parameter, looks for a global `db` variable if one is not provided, and dies if neither are available.

### `updateRecord($values, $id = false)`
This function updates (or adds) a record with the provided values and id (if one is provided).
`values` should be an array with keys that correspond to `data` table fields without the `data_` prefix. For example `name` as the key for the value of `data_name`:
`$values = [
'name' => 'Title of data'
];`

`id` is an optional parameter to account for situations where the same code may be run for updates and inserts.

### addRecord($values, $metas = false)
This is the Insert companion of update above. It will insert a record with the provided values, structured as above. Developers can also provide meta data in an array structured like this: `$metas = [ 'meta_name' => 'meta_value'];` which will be inserted along side the record.

### addMetas($record_id, $values)
This function inserts meta data for the record provided in a values array structured like the metas array above: `$values = [ 'meta_name' => 'meta_value'];`

### updateMetas($record_id, $values)
This function checks for the existence of meta values, updates if they do exist, and inserts otherwise. Unless performance is a priority, this is the suggested function for adding/updating meta data.

### removeMetas($record_id, $values)
This function deletes the provided meta data. `values` is structured like this: `$values = [ 'meta_name' ];`

### getRecords($options, $meta = false)
This function returns records that match the options set.

Possible options are:

`metas`, an array of data_meta_name values to return with the results. These meta results will be returned with their data_meta_name as their key in the record: `$records = [ ['data_id' => 1, ... , '{data_meta_name}' => '{data_meta_value}'], ... ];`

`type`, corresponds to `data_type`

`search_type`, perform a LIKE search on the field `data_type` for the provided value

`user`, corresponds to `user_key`

`user_key`, an alias of `user` for developers who want to be more specific

`status`, corresponds to `data_status`

`name`, corresponds to `data_name`

`search_name`, performs a LIKE search on the field `data_name` for the provided value

`parent`, corresponds to `data_parent`

`slug`, corresponds to `data_slug`

`search_slug`, performs a LIKE search on the field `data_slug` for the provided value

`id`, corresponds to `data_id`

`content`, performs a LIKE search on the field `data_content` for the provided value. **Note:** this field does not have a search counterpart because this is the default behavior

`orderby`, this should be the full ORDER BY statement you would like to use minus 'ORDER BY' **Note:** in most cases this can simply be a field name like `last_edit`

`limit`, this should be the full LIMIT statement you would like to use minus 'LIMIT' **Note:** in most cases this can be a simple integer

The function returns an array of results, with optional meta data. As written this data is not returned with a JOIN but provided as a second array inside the 'meta' key.


### getRecord($options, $meta = false)
This is the single record equivalent of the above function and supports all the same `options` except the `meta` options.

### getMetas($id, $options = false)
This function returns meta data for the record_id provided that matches the given options

Possible options are:

`name`, corresponds to `data_meta_name`

`search_name`, performs a LIKE search on the field `data_meta_name` with the value provided

`content`, performs a LIKE search on the field `data_meta_content` with the value provided

The function returns an array with the following structure: `$array = [ 'data_meta_name' => 'data_meta_value' ];`

### removeRecord($id)
This function removes the record with the given ID as well as all associated meta data

### *private* metaComplex($options)
This function constructs JOIN queries to optimize fetching meta data `getRecords` passes options to this function if the `meta` options is present in the array, but `metaComplex` only supports a subset of options with two additional options not considered by `getRecords`

The available options are:

`type`, unchanged

`id`, unchanged

`parent`, unchanged

`search_name`, unchanged

`search_content`, an alias of `content` will likely be changed to `content` in the future to fall into specification with `getRecords`

`search_meta`, a string or array of strings of `data_meta_name` values

`search_meta_mode`, switches `search_meta` between a LIKE search and an = search. Takes the following values `like` or `strict`

Returns an array of records with meta data JOINed as if it were a single record.

### *private* buildParam($option, $field, $friendly = false, $compare = '=')
This function is used to assemble the `params` and `where` arrays for queries

### *private* metaJoin($fields)
This function builds the raw SQL for the join queries.

