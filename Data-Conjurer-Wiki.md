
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
## Entity
Entity presents a definition of a database table. It contains two properties: name and properties. Both properties are required for a valid definition.
1. **name** - The name of the entity; it doesn't have to match the actual database table name, but it is recommended to do so.
2. **Properties** - A set of property definitions. Each property can be mapped to a database column.
Following is a sample entity definition
```yaml
  - name: country
    properties:
      - name: "id"
        type: "sequence"
        index:
          id: 0
      - name: "name"
        type: "text"
        constraints:
          - type: size
            min: 0
            max: 20
      - name: "code"
        type: "text"
        constraints:
          - type: length
            max: 2
```
The above entity definition can be used to generate data for the following MySQL table
```sql
CREATE TABLE `country` (
  `id` int unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(20) NOT NULL,
  `code` char(2) NOT NULL,
  PRIMARY KEY (`id`)
)
```
## Property
Property is an abstraction of a database column. It has four properties:
1. **name** - A (column) name to identify the property
2. **type** - A predefined data type for generation
3. **index** - A unique constraint enforced on one or multiple properties under same entity, can be used to define database primary key or unique index
4. **constraints** -  A list of `Constraint` definition to provide rules for the data generation
5. **reference** - The way to identify a value is provided by another entity. It's how a database foreign key is defined.
### Type
The following five property types can be used for this tool
| Type     | Description                                                   |
|----------|---------------------------------------------------------------|
| sequence | An auto incremental number, by default starting at 0.         |
| text     | Any text value                                                |
| number   | Any decimal number value, such as 100, -54 or 99.99           |
| date     | A date value, the output format is "yyyy-MM-dd"               |
| datetime | A date time value, the output format is "yyyy-MM-dd HH:mm:ss" |
### Index
An index definition contains three parts: id, type and qualifier.
1. **id** - id should be a non-negative integer. The property is used as primary key when its value is 0 which will generate sequence starting with 1 when the property type is `sequence`
2. **type** - An integer number, allowed value are 0(regular index), 1(set index) and 2 (non circular index). 
3. **qualifier** - An integer used for `non circular index`, allowed value is 1 and 2.
#### Regular Index
A regular index only enforce unique combination.
**Sample regular index ** 
```yaml
properties:
  - name: "product_id"
    type: "sequence"
    index:
      id: 1
  - name: "order_id"
    type: "sequence"
    index:
      id: 1
```
The above definition allows the following combination of product_id and order_id to be generated
```json
[
  {"product_id": 1, "order_id": 1},
  {"product_id": 2, "order_id": 1},
  {"product_id": 1, "order_id": 2},
  {"product_id": 2, "order_id": 3},
  {"product_id": 3, "order_id": 2}
]
```
#### Set Index
A set index enforces the unique combination regardless of element order. Values of [1, 2] and [2, 1] are treated as the same value.
**Sample set index ** 
```yaml
properties:
  - name: "product_id"
    type: "sequence"
    index:
      id: 1
      type: 1
  - name: "order_id"
    type: "sequence"
    index:
      id: 1
      type: 1
```
With above index definition, same five entries generated in the regular index example will be reduced to the following three
```json
[
  {"product_id": 1, "order_id": 1},
  {"product_id": 2, "order_id": 1},
  {"product_id": 2, "order_id": 3}
]
```