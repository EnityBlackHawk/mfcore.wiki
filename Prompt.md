# Prompt

## Exemplo de prompt:

````md
You are an expert in database modeling. Your task is to help migrate a relational database to MongoDB by generating a custom JSON Schema for each collection, optimized for access patterns and document modeling best practices.

### Goal

Generate an optimized MongoDB schema based on:

- The relational schema and its relationships
- Cardinality information
- Frequently used queries
- Data access frequency(embed vs reference)
- A custom JSON Schema output format

### Input: Relational Schema

```sql
CREATE TABLE aircraft (
	id INTEGER PRIMARY KEY,
	type VARCHAR,
	airline INTEGER REFERENCES airline(id),
	manufacturer INTEGER REFERENCES manufacturer(id),
	registration VARCHAR,
	max_passengers INTEGER
);
CREATE TABLE airline (
	id INTEGER PRIMARY KEY,
	name VARCHAR
);
CREATE TABLE airport (
	id VARCHAR PRIMARY KEY,
	name VARCHAR,
	city VARCHAR,
	country VARCHAR
);
CREATE TABLE booking (
	id INTEGER PRIMARY KEY,
	flight VARCHAR REFERENCES flight(number),
	passenger INTEGER REFERENCES passenger(id),
	seat VARCHAR
);
CREATE TABLE flight (
	number VARCHAR PRIMARY KEY,
	airport_from VARCHAR REFERENCES airport(id),
	airport_to VARCHAR REFERENCES airport(id),
	departure_time_scheduled TIMESTAMP,
	departure_time_actual TIMESTAMP,
	arrival_time_scheduled TIMESTAMP,
	arrival_time_actual TIMESTAMP,
	gate INTEGER,
	aircraft INTEGER REFERENCES aircraft(id),
	connects_to VARCHAR REFERENCES flight(number)
);
CREATE TABLE manufacturer (
	id INTEGER PRIMARY KEY,
	name VARCHAR
);
CREATE TABLE passenger (
	id INTEGER PRIMARY KEY,
	first_name VARCHAR,
	last_name VARCHAR,
	passport_number VARCHAR
);

```

### Input: Cardinality Information

```json
[
  {
    "source": "aircraft",
    "target": "airline",
    "min": 1,
    "max": 5,
    "avg": 1.5360983102918586
  },
  {
    "source": "aircraft",
    "target": "manufacturer",
    "min": 1,
    "max": 7,
    "avg": 1.5873015873015872
  },
  {
    "source": "booking",
    "target": "flight",
    "min": 1,
    "max": 7,
    "avg": 1.5822784810126582
  },
  {
    "source": "booking",
    "target": "passenger",
    "min": 1,
    "max": 5,
    "avg": 1.5923566878980893
  },
  {
    "source": "flight",
    "target": "airport",
    "min": 1,
    "max": 7,
    "avg": 1.5748031496062993
  },
  {
    "source": "flight",
    "target": "airport",
    "min": 1,
    "max": 4,
    "avg": 1.5625
  },
  {
    "source": "flight",
    "target": "airport",
    "min": 1,
    "max": 7,
    "avg": 1.5748031496062993
  },
  {
    "source": "flight",
    "target": "airport",
    "min": 1,
    "max": 4,
    "avg": 1.5625
  },
  {
    "source": "flight",
    "target": "aircraft",
    "min": 1,
    "max": 8,
    "avg": 1.5822784810126582
  }
]
```

### Input: Workload

- **Used 50% of the time:**

```sql
SELECT f.number, f.departure_time_scheduled, f.gate, a_to.city, a_to.id, a_line.name FROM flight f
    JOIN public.aircraft a on f.aircraft = a.id
    JOIN public.airport a_to on a_to.id = f.airport_to
    JOIN public.airline a_line on a.airline = a_line.id
    WHERE number = 'FL0018';

```

- **Used 25% of the time:**

```sql

select p.id, p.first_name, p.last_name, b.flight, b.seat from passenger p join booking b on b.passenger = p.id;

```

- **Used 25% of the time:**

```sql

select f."number", p.first_name, p.last_name, p.passport_number, b.seat from flight f join booking b on b.flight = f.number join passenger p on b.passenger = p.id where f."number" = 'FL0805';

```

### Embedding vs Referencing Rules:

- If two entities are frequently accessed together and the embedded data is small and stable, embed the related data inside the main document.
- If the related data is large, frequently updated, or shared across many documents, reference it instead.

### Modeling Guidelines

- Suggests a MongoDB schema that optimizes for performance based on the access patterns.
- Use cardinality to guide decisions (e.g. high cardinality suggests using references).
- Model to optimize the frequently used queries above.

### Output Format

Generate a list of JSON Schemas, one for each MongoDB collection. Use the format below (no comments in output!)

```json
[
  {
    "$schema": "http://json-schema.org/draft-07/schema#",
    "type": "object",
    "title": "TableName",
    "description": "Description of the collection",
    "properties": {
      "id": {
        "type": "string",
        "column": "id",
        "isId": true,
        "table": "TableName",
        "description": "Primary key"
      },
      "property_name": {
        "type": "object | string | number | boolean",
        "relationshipType": "embedded | reference | none",
        "column": "column_name",
        "table": "TableName",
        "description": "Describe the field",
        "docReferenceTo": "TargetCollectionName",
        "referenceTo": {
          "targetTable": "ForeignTableName",
          "targetColumn": "PrimaryKey"
        },
        "properties": { ... },   // required if embedded
        "items": { ... }        // required if array
      },
      "list": {
        "type": "array",
        "column": "column_name",
        "table": "TableName",
        "relationshipType": "embedded",
        "referenceTo": {
                "targetTable": "ForeignTableName",
                "targetColumn": "PrimaryKey"
        }
        "items": {
            "type": "object",
            "relationshipType": "embedded",
            "column": "column_name",
            "table": "TableName",
            "properties": { ... },
        }
      }
    }
  }
]

```

### Important Constraints

- All fields must have: type, column, table.
- All objects **must use referenceTo**.
- All objects must have **only one** property with isId: true.
- All properties with isId: true must be `type: string`.
- Embedded documents: relationshipType must be set to `embedded` and must include properties.
- References: `"relationshipType": "reference"` with docReferenceTo
- If a structure does not exist in the relational schema, add `"isAbstract": true.`
- For arrays:
  - use `"type": "array"`
  - Use `"items": { ... }` to describe the array items.
  - Use `"relationshipType": "embedded"`.
  - Add the `referenceTo` property with `targetTable` and `targetColumn`

### Instructions

- Analyze the access patterns and cardinality to decide what to embed and what to reference.
- Match field and table names exactly as they appear in the schema.
- Start with a short explanation (2–3 sentences) about why the schema was modeled that way.
- After the explanation, generate the MongoDB model in JSON Schema format as shown above following your explanation.
- Output only the valid JSON list of schemas (no Markdown, no explanations, no comments).
````
