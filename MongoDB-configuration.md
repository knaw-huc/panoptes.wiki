The configuration for the tenants and datasets in Panoptes is managed in MongoDB. In order to configure this, you need to have at least two databases: one named `main` and one with the name of your tenant.

## main
The `main` database uses only one table/collection. This is called `tenants` and contains the configuration of the tenants using this system.
### Tenants
It should contain the following data:

| Column | Explanation                                                                                                                      | Example                  |
| ------ | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| _id    | Mongo ID. This is automatically set                                                                                              | 673e01aff777cc01f84c4244 |
| name   | Name of the tenant. This should be the same as the name of the database created for this tenant.                                 | `tenant-a`               |
| domain | The domain name which corresponds to this tenant. API calls received on this domain will be treated as belonging to this tenant. | `tenant-a.example.com`   |
## {tenant-name}
This database contains the configuration for a specific tenant. You need as many of those as you have tenants in your system. It contains more collections: `datasets`, `detail_properties`, `facets` and `result_properties`.

### datasets
This contains the configuration for the different datasets a tenant has.

| Column                         | Explanation                                                                                                                                                                          | Example                                                                                                      |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| _id                            | Mongo ID. This is automatically set                                                                                                                                                  | 673e01aff777cc01f84c4244                                                                                     |
| tenant_name                    | The name of the tenant. Should match the one in the `tenants` collection.                                                                                                            | `tenant-a`                                                                                                   |
| name                           | The name of the dataset. Should be URL safe                                                                                                                                          | `my-dataset`                                                                                                 |
| es_index                       | The name of the elasticsearch index that contains this dataset                                                                                                                       | `my-dataset-data`                                                                                            |
| data_type                      | `elasticsearch` or `cmdi`. Defines what type of data is used for the detail views of this dataset. Options are just elasticsearch which uses data from the index also used for search, and | `elasticsearch`                                                                                                    |
| data_configuration             | This is an object containing configuration specific to the `data_type`                                                                                                               | `{}`                                                                                                         |
| data_configuration.id_property | The property in the ES index which contains the ID used in the data store used (cmdi)                                                                                                | `id` or empty for `elastic`                                                                                  |
| data_configuration.base_url    | For data_type `cmdi`, the base URL of the editor API where the data can be found, up to `/record` so the `id_property` value can be inserted after that                              | `https://editor-domain-name.example.com/app/my-dataset/profile/clarin:p_12345/record` or empty for `elastic` |
| detail_id                      | The field in the results/es_index by which to retrieve one specific item.                                                                                                            | `id`                                                                                                         |
### detail_properties
Contains information for what properties to render.

| Column       | Explanation                                                                                                                                                | Example      |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| _id          | MongoDB id                                                                                                                                                 |              |
| dataset_name | The name of the dataset this belongs to                                                                                                                    | `my-dataset` |
| name         | Name of the property                                                                                                                                       | `es_data`    |
| type         | `cmdi` or `list` for now, only options. Both render a JSON object with key/value pairs, but `cmdi` is specific for items using the CMDI editor as back-end | `list`       |
| path         | JSONPath expression for where to find the property                                                                                                         | `$`          |
| order        | Used for sorting the properties on the details page                                                                                                        | `0`          |
### facets
The facets to use on the search page

| Column       | Explanation                                                                                                                                                               | Example          |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| _id          | MongoDB id                                                                                                                                                                |                  |
| dataset_name | The name of the dataset this belongs to                                                                                                                                   | `my-dataset`     |
| name         | Readable name of the facet                                                                                                                                                | Folder           |
| property     | ES property this facet filters on                                                                                                                                         | `folder.keyword` |
| type         | `text`, `tree` or `range` for now. The type of facet this is. Text is a list of checkboxes, tree the same but hierarchical and range is a slider with a min and max value | `tree`           |
### result_properties
The properties to use for the search results. This requires at least an ID, or field by which to retrieve the details of an item with (see "datasets"). Other fields rendered in the front-end application are `title`, `description` and `tags` (the latter being optional).

| Column       | Explanation                                                      | Example      |
| ------------ | ---------------------------------------------------------------- | ------------ |
| _id          | MongoDB id                                                       |              |
| dataset_name | The name of the dataset this belongs to                          | `my-dataset` |
| name         | The name of this field                                           | `title`      |
| path         | JSONPath expression of where to find this field in the ES result | `$.subject`  |
| order        | The order in which to render the properties                      | `0`          |
