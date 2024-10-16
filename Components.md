# Components

This page describes some of the components and their responsibilities.

## Step

Class: [IMfMigrationStep]()

This components are the steps of the migration, each step has:

- `InputType` which are the parameter passed into the step by the previous step.
- `OutputType` which are the return of the step, and will passed to the next step.

Some steps needs extra parameters to work. For this cases the [`@Injected` and `@Export` annotations](#injected-and-export-fields) must be used.

[The list of default steps can be found here]()

## Factory

All the steps must be instantiated by the [MfMigrationStepFactory]() class with the respective method. **Example:**

```java
MfMigrationStepFactory mfMigrationStepFactory = new MfMigrationStepFactory();

// Create a GenerateJavaCodeStep, passing a required param (credentials) and an observer which are optional:
IMfMigrationStep migrateDatabaseStep = mfMigrationStepFactory.createMigrateDatabaseStep(credentials, observer);
```

## Observer

Class: [IMfStepObserver]()

Each Step can holds any number of observers

The observers must implement the following callbacks:

- `OnStepStart`: Called when the Step starts;
- `OnStepEnd`: Called when the Step ends;
- `OnStepCrash`: Called when the Step couldn't end because an critical error ocurred;
- `OnStepError`: Called when an error ocurred but was not critical.

> **ⓘ** The management of observers is implemented by [MfMigrationStepEx]()

## Injected and Export fields

Classes: [[@Injected](), [@Export]()]

In some flows, two Steps needs to communicate between each other, but they are not positioned consecutively in the pipeline, so the conventional `InputType` and `OutputType` parameter passing can't be used. For this cases, two annotations were created:

- `@Injected`: Indicates that the field value must be provided for some other source.
- `@Export`: Indicates that the value of this field will be used for some other step.

Before the execution of a step, the [Migrator](#migrator) call a [Binder](#binder) to inject all the stored values into the fields annotated with `@Injected`.

After the execution of the step, the [Migrator](#migrator) call the `export` method of the step to store in a [Binder](#binder) all the values of their fields annotated with `@Exported`.

> **&#9432;** The export method is implemented by [MfMigrationStepEx]()


### Usage example:

```java
public class SomeStep {

    @Injected(DefaultInjectParams.LLM_KEY) // Passing the name of this parameter
    private String llm_key;

    @Export(DefaultInjectParams.DB_METADATA) // Passing the name of this parameter
    private DbMetadata mdb;
}
```

The values injected and exported is hold by a [Binder](#binder)


## Binder

Interface: [IMfBinder]()

This components stores the values which will be injected into Steps. Must be created and passed into the [Migrator](#migrator) component's constructor.

Steps can import or export objects to the binder, but if a step needs an objects that wasn't exported for any Step, the user must provided:

```java
// Create a Binder
IMfBinder binder = new MfMigrator.Binder()

// Bind values
binder.bind(DefaultInjectParams.LLM_KEY, System.getenv("LLM_KEY"));
binder.bind("some_param_name", "some object");

// ...
```

> ⓘ The binder is implemented by [Migrator.Binder]()

## Migrator

Class: [MfMigrator]()

Responsible for calling the steps, validate input and output parameter, as well as calling the binder the inject values into steps.

### Usage example:

```java
MfMigrator mfMigrator = new MfMigrator(
    binder, // Binder object
    List.of( // List of steps which will be executed
        generateJavaCodeStep,
        migrateDatabaseStep
    )
);
// Start the pipeline, passing the first step's parameter
Object result = mfMigrator.execute(model)
```
