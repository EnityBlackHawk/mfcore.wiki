# JSON Schema Type:

JSON Schema is a well-know way to represent JSON objects, for that reason is used to represent the schema of the target database (MongoDB). However, the standard JSON Schema does not provide enough information needed by the application, such as information about the RDB (tables, columns).

For that reason, new properties were created to provide the missing information:

| Property         | Description                                                      |   Type    | Default | Required                            |
| :--------------- | :--------------------------------------------------------------- | :-------: | :-----: | :---------------------------------- |
| `isId`           | If this property is the id of the document                       |   bool    |  false  | No                                  |
| `isAbstract`     | If this object is only for grouping other properties             |   bool    |  false  | No                                  |
| `column`         | The column from where the value for this property comes          |  string   |  none   | Except on root                      |
| `table`          | The table from where the value for this property comes           |  string   |  none   | Except on root                      |
| `reference`      | If this property is a reference to another document (DBRef)      |   bool    |  false  | No                                  |
| `docReferenceTo` | The name of the collection that this property references         |  string   |  none   | Only if `reference`                 |
| `referenceTo`    | Describes the primary key of the RDB relationship                | Reference |  none   | When the property is a relationship |
| `projection`     | The name of the column that will be projected into this property |  string   |   \*    | No                                  |

#### Example:

This is an example of a schema:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Aircraft",
  "properties": {
    "id": {
      "type": "string",
      "column": "id",
      "table": "aircraft",
      "description": "The unique identifier for an aircraft",
      "isId": true
    },
    "registration": {
      "type": "string",
      "column": "registration",
      "table": "aircraft",
      "description": "Registration for the aircraft"
    },
    "airline": {
      "type": "Airline",
      "column": "airline",
      "table": "aircraft",
      "referenceTo": {
        "targetTable": "Airline",
        "targetColumn": "id"
      }
    }
  }
}
```

> &nbsp; <br>
> Note that JSON Schema's default property, such as `title`, `type` and `properties` are used too
> <br> &nbsp;
