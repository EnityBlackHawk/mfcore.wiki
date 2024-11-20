# IMfMigrationStep

Type: **Interface**

| Return  | Method                            | Description                                                  |
| :-----: | --------------------------------- | ------------------------------------------------------------ |
| Object  | execute(Object input)             | Action to be executed                                        |
|  void   | export(IMfBinder binder)          | Export the fields annotated with @Export                     |
| boolean | hasValidOutput(Object selfOutput) | Verify if the result of this step is valid                   |
| boolean | hasValidInput(Object input)       | Verify if the input this step is valid                       |
| boolean | validateOutput(Object output)     | Verify if the result of this step is valid - notify if false |
| boolean | validateInput(Object input)       | Verify if the input this step is valid - notify if false     |

> ⓘ Implementing this interface is **not recommended**, extend [MfMigrationStepEx]()

# MfMigrationStepEx<TInput, TOutput>

Type: **Abstract class**

This class provides some extra functionality for Steps, default implementation for some [IMfMigrationStep](#imfmigrationstep) steps. For this reason, extend this class is recommended instead of implementing the IMfMigrationStep.

### Templated types

|  Name   | Description                                               |
| :-----: | --------------------------------------------------------- |
| TInput  | Type of the input parameter (parameter of execute method) |
| TOutput | Type of the output parameter (return of execute method)   |

# DefaultInjectParams

Type: **Enum**

Defining the name of some default parameter to be used in the IMfBinder

### Default Inject Params:

| Name                | Type                       | Description                                                       |
| :------------------ | :------------------------- | ----------------------------------------------------------------- |
| UNSET               | -                          | Uses the name of the field                                        |
| LLM_KEY             | String                     | API Key of the LLM                                                |
| DB_METADATA         | DbMetadata                 | RDB's metadata                                                    |
| PROMPT_DATA_VERSION | Integer                    | PromptData's version used in the current pipeline                 |
| MONGO_CREDENTIALS   | MongoConnectionCredentials | MongoDB's credentials                                             |
| MONGO_CONNECTION    | MongoConnection            | MongoDB's connection                                              |
| MIGRATION_SPEC      | MigrationSpec              | The user-defined configurations of the migration                  |
| LLM_SERVICE         | LLMService                 | The service responsible for make requests to LLM and handle cache |

# CachePolicy

Type: **Enum**

Defining the cache policy of the LLMService

The cache is based on the prompt, so all requests are stored as cache. If the same prompt was used before, the cache will be used instead of making the request to the LLM

| Name       | Description                                                         |
| :--------- | :------------------------------------------------------------------ |
| NO_CACHE   | No cache is nether saved or loaded (always make the request to LLM) |
| DEFAULT    | Uses cache if available                                             |
| CACHE_ONLY | Only use the cache (never make the request to LLM)                  |
