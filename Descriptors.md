## MfMigratorDesc

Describes the behaver of the `MfMigrator`.

### Options:

| Variable       | Description                                                                        |          Type          |    Default value    |
| :------------- | :--------------------------------------------------------------------------------- | :--------------------: | :-----------------: |
| steps          | A list of steps that will be executed <br> The steps will be executed in the order | List<IMfMigrationStep> |          -          |
| binder         | Binder used in the MfMigrator pipeline                                             |       IMfBinder        | `MfMigrator.Binder` |
| llmServiceDesc | LLMService descriptor <br> Used to create a LLMService                             |     LLMServiceDesc     |  `LLMServiceDesc`   |
| printStream    | Used to write de logs                                                              |      PrintStream       |    `System.out`     |

## LLMServiceDesc

Describes the behaver of the `LLMService`.

### Options:

| Variable    | Description                                                                       |    Type     |                 Default value                 |
| :---------- | :-------------------------------------------------------------------------------- | :---------: | :-------------------------------------------: |
| llm_key     | API key used in the requests                                                      |   String    |                       -                       |
| model       | The LLM model that will be used                                                   |   String    | `OpenAiChatModelName.GPT_4_O_MINI.toString()` |
| temp        | Temperature of LLM                                                                |   double    |                     `0.5`                     |
| cachePolicy | How the cache will be used in the requests <br> To read more [check here](Classes#cachepolicy) | CachePolicy |            ` CachePolicy.DEFAULT`             |
