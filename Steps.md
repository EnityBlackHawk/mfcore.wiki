## Steps

| Name                 | Description                                            | Input type              | Output type             | Injected values                   | Exported values                 |
| :------------------- | :----------------------------------------------------- | :---------------------- | :---------------------- | :-------------------------------- | :------------------------------ |
| AcquireMetadataStep  | Acquire the metadata of the data base                    | Credentials             | MetadataInfo            | [LLM_KEY]                         | [DB_METADATA]                   |
| GenerateModelStep    | Generate a MongoDB model based on the metadata         | MetadataInfo            | Model                   | [LLM_KEY]                         | [prompt, llm_response]          |
| GenerateJavaCodeStep | Generate Java classes based on provided model          | Model                   | GeneratedJavaCode       | [LLM_KEY]                         | -                               |
| MigrateDatabaseStep  | Migrate the database using the provided classes        | GeneratedJavaCode       | MigrationDatabaseReport | [_MONGO_CONNECTION_, DB_METADATA] | [MONGO_CONNECTION, DB_METADATA] |
| VerificationStep     | Verify the database                                    | MigrationDatabaseReport | VerificationReport      | [DB_METADATA, MONGO_CONNECTION]   | -                               |
| BenchmarkStep        | Run a benchmark of the database using provided queries | IQueryExecutor          | BenchmarkResultList     | -                                 | -                               |
