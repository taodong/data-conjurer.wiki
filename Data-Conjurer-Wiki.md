
# Concepts
The data conjurer tool, designed for efficient data generating, separates the input into two components: the reusable schema defining database structures, and the adaptable plan specifying desired output.
The following table is a quick reference between the terminology used between the tool and MySQL database
| Terminology  | MySQL       | Description                                                |
|--------------|-------------|------------------------------------------------------------|
| schema       | schema      | Map to a MySQL Database Schema                             |
| entity       | table       | Map to a MySQL Table                                       |
| property     | column      | Map to a MySQL Column                                      |
| index        | index       | Map to a database index, such as primary key, unique index |
| reference    | foreign key | Map to a database foreign key                              |
| entity entry | data row    | Map to a predefined data row                               |

# Define Schema
## Schema
A database schema is defined through a YAML file. It contains two required properties:
1. **name** - The name of the schema; it doesn't have to match the actual database schema name, but it is recommended to do so.
2. **entities** - A set of entity definitions. At least one entity is required. Entities with the same name are considered duplicates, which will cause an error.  

The following is a sample schema with name "text" and an entity "country"
```yaml
name: test
entities:
  - name: country
    properties:
      - name: "id"
        type: "sequence"
        index:
          id: 0
```
This schema definition is equivalent to the a MySQL schema "test" with the following structure 
```sql
CREATE TABLE `country` (
  `id` int unsigned NOT NULL AUTO_INCREMENT,
  PRIMARY KEY (`id`)
);
``` 
