In order to use the destination-side wrapper script, a local TinyDB instance should be created, with rows following this schema:

| field name | type | description |
| --- | --- | --- |
| `collection_key` | string | unique identifier for the set of resources (collection) |
| `institution_key` | string | unique identifier for the institution |
| `resourcelist_url` | string | URL of the collection's ResourceList (or ResourceListIndex) |
| `changelist_url` | string | URL of the collection's Changelist (or ChangeListIndex) |
| `url_map_from` | string | portion of each resource's URL that should be mapped to a local filesystem path |
| `file_path_map_to` | string | local filesystem path where each resource will be put upon synchronization |
| `new` | boolean | whether or not a baseline synchronization has been performed on the collection |