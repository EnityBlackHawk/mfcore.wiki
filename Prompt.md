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
CREATE TABLE date (
	dateid SMALLINT PRIMARY KEY,
	caldate DATE,
	day CHAR,
	week SMALLINT,
	month CHAR,
	qtr CHAR,
	year SMALLINT,
	holiday BIT
);
CREATE TABLE event (
	eventid INTEGER PRIMARY KEY,
	venueid SMALLINT REFERENCES venue(venueid),
	catid SMALLINT REFERENCES eventcategory(catid),
	dateid SMALLINT REFERENCES date(dateid),
	eventname VARCHAR,
	starttime TIMESTAMP
);
CREATE TABLE eventcategory (
	catid SMALLINT PRIMARY KEY,
	catgroup VARCHAR,
	catname VARCHAR,
	catdesc VARCHAR
);
CREATE TABLE listing (
	listid INTEGER PRIMARY KEY,
	sellerid INTEGER REFERENCES users(userid),
	eventid INTEGER REFERENCES event(eventid),
	dateid SMALLINT REFERENCES date(dateid),
	numtickets SMALLINT,
	priceperticket NUMERIC,
	totalprice NUMERIC,
	listtime TIMESTAMP
);
CREATE TABLE sales (
	salesid INTEGER PRIMARY KEY,
	listid INTEGER REFERENCES listing(listid),
	sellerid INTEGER REFERENCES users(userid),
	buyerid INTEGER,
	eventid INTEGER REFERENCES event(eventid),
	dateid SMALLINT,
	qtysold SMALLINT,
	pricepaid NUMERIC,
	commission NUMERIC,
	saletime TIMESTAMP
);
CREATE TABLE users (
	userid INTEGER PRIMARY KEY,
	username CHAR,
	firstname VARCHAR,
	lastname VARCHAR,
	city VARCHAR,
	state CHAR,
	email VARCHAR,
	phone CHAR,
	likesports BIT,
	likeconcerts BIT,
	likecomedy BIT,
	liketheater BIT,
	likemovies BIT,
	likefestivals BIT,
	likegaming BIT,
	liketravel BIT,
	liketech BIT,
	likefood BIT
);
CREATE TABLE venue (
	venueid SMALLINT PRIMARY KEY,
	venuename VARCHAR,
	venuecity VARCHAR,
	venuestate CHAR,
	venueseats INTEGER
);

```

### Input: Cardinality Information

```json
[
  {
    "source": "event",
    "target": "venue",
    "min": 16,
    "max": 81,
    "avg": 43.127450980392155
  },
  {
    "source": "event",
    "target": "eventcategory",
    "min": 500,
    "max": 4998,
    "avg": 2199.5
  },
  {
    "source": "event",
    "target": "date",
    "min": 11,
    "max": 39,
    "avg": 24.104109589041094
  },
  {
    "source": "listing",
    "target": "users",
    "min": 1,
    "max": 15,
    "avg": 3.92979340192716
  },
  {
    "source": "listing",
    "target": "event",
    "min": 1,
    "max": 48,
    "avg": 22.029869535362785
  },
  {
    "source": "listing",
    "target": "date",
    "min": 9,
    "max": 658,
    "avg": 527.3890410958904
  },
  {
    "source": "sales",
    "target": "listing",
    "min": 1,
    "max": 5,
    "avg": 1.7060662419373986
  },
  {
    "source": "sales",
    "target": "users",
    "min": 1,
    "max": 19,
    "avg": 3.9704385863934615
  },
  {
    "source": "sales",
    "target": "event",
    "min": 1,
    "max": 55,
    "avg": 20.26033834586466
  }
]
```

### Input: Workload

- **Used 25% of the time:**

```sql
SELECT e.eventname, e.starttime, v.venuecity, v.venuestate
FROM event e
JOIN venue v ON e.venueid = v.venueid
WHERE e.starttime > '2005-01-01 00:00'
  AND v.venuecity = 'San Francisco';
```

- **Used 15% of the time:**

```sql
SELECT ec.catname, e.eventname, e.starttime
FROM event e
JOIN eventcategory ec ON e.catid = ec.catid
WHERE ec.catname = 'Musicals';
```

- **Used 35% of the time:**

```sql
SELECT l.listid, u.username, l.numtickets, l.priceperticket, l.listtime
FROM listing l
JOIN users u ON l.sellerid = u.userid
WHERE l.eventid = 123
ORDER BY l.priceperticket ASC;
```

- **Used 20% of the time:**

```sql
SELECT d.month, d.year, SUM(s.qtysold) AS total_tickets, SUM(s.pricepaid) AS revenue
FROM sales s
JOIN date d ON s.dateid = d.dateid
GROUP BY d.month, d.year
ORDER BY d.year DESC, d.month DESC;
```

- **Used 15% of the time:**

```sql
SELECT DISTINCT e.eventname, e.starttime, ec.catname
FROM users u
JOIN listing l ON u.userid = l.sellerid
JOIN event e ON l.eventid = e.eventid
JOIN eventcategory ec ON e.catid = ec.catid
WHERE u.userid = 395
  AND (
    (u.likesports = true AND ec.catgroup = 'Sports') OR
    (u.likeconcerts = true AND ec.catgroup = 'Concerts') OR
    (u.liketheater = true AND ec.catgroup = 'Shows')
  )
  AND e.starttime > '2005-01-01 00:00';
```

- **Used 10% of the time:**

```sql
SELECT e.eventname, SUM(s.qtysold) AS total_tickets,
       SUM(s.pricepaid) AS total_revenue,
       SUM(s.pricepaid) - SUM(s.commission) AS net_revenue
FROM sales s
JOIN event e ON s.eventid = e.eventid
GROUP BY e.eventname
ORDER BY net_revenue DESC;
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
