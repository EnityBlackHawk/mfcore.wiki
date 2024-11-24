# Explanation:

<img src="strategy.jpg" width="700"/>

## Procedures:

### Generate schema specification:

Generate a schema specification describing how the documents should be structured:

- The type of each field
- The table and column from where this fields gets their value

#### Example:

This is an example of a schema:

```json
[
  {
    "__collection__": "Alunos",
    "fields": {
      "id": { "type": "string", "column": "id", "table": "Alunos" },
      "name": { "type": "string", "column": "name", "table": "Alunos" },
      "endereco": {
        "rua": { "type": "string", "column": "rua", "table": "Alunos" },
        "numero": { "type": "string", "column": "numero", "table": "Alunos" },
        "cidade": { "type": "string", "column": "cidade", "table": "Alunos" }
      }
    }
  },
  {
    "__collection__": "Turma",
    "fields": {
      "id": { "type": "string", "column": "id", "table": "Turma" },
      "materia": { "type": "string", "column": "materia", "table": "Turma" }
    }
  }
]
```

### Generate code specification:

Based on the schema represented by the JSON, the LLM will generate another JSON that represents the code metadata such as:

- Classes
- Fields
- Types
- Annotations

With this information, an algorithm will generate Java code.

### Example:

This code specification JSON:

```json
{
  "className": "Alunos",
  "annotations": ["org.springframework.data.mongodb.core.mapping.Document"],
  "fields": [
    {
      "name": "id",
      "type": "java.lang.String",
      "annotations": ["org.springframework.data.annotation.Id"]
    },
    {
      "name": "name",
      "type": "java.lang.String",
      "annotations": []
    },
    {
      "name": "endereco",
      "type": "Endereco",
      "annotations": []
    }
  ]
}
```

Translates to this Java class:

```java
import org.springframework.data.mongodb.core.mapping.Document;
import org.utfpr.mf.annotation.FromRDB;

@Document()
@lombok.Data()
public class Turma {

    @org.springframework.data.annotation.Id()
    @FromRDB(type = string, column = id, table = Turma)
    private java.lang.String id;

    @FromRDB(type = string, column = materia, table = Turma)
    private java.lang.String materia;
}
```
> &nbsp; <br>
> Note that `type`, `column` and `table` from the schema specification is used in the `@FromRDB` annotation. This information will be used migrate the data between RDB and MongoDB.
> <br> &nbsp;
