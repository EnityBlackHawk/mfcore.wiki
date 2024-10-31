# Step-by-Step

## 1. Import the library and dependencies

To import the library into your project, first you need to build it and publish to the Maven local repository:

### 1.1 Clone and build de project:

**For Linux:**

```bash
git clone https://github.com/EnityBlackHawk/mfcore.git
cd mfcore
./gradlew publishToMavenLocal
```

**For Windows:**

```cmd
git clone https://github.com/EnityBlackHawk/mfcore.git
cd mfcore
.\gradlew.bat publishToMavenLocal
```

### 1.2 Import the library on the target project:

#### 1.2.1 Using a Gradle project:

```kotlin
implementation("org.utfpr.mf:mfcore:1.1-SNAPSHOT")
```

#### 1.2.1 Using a Maven project:

```xml
<dependency>
    <groupId>org.utfpr.mf</groupId>
    <artifactId>mfcore</artifactId>
    <version>1.1-SNAPSHOT</version>
</dependency>
```

### 1.2 Adding the SGDBs driver:

The MfCore library uses the JDBC API to communicate with databases, so make sure to add the specific driver for your database

## 2. Configure connections:

As the user, you don´t need to connect to the database now, you just need to provide the credentials and the Steps will make when its necessary.

### 2.1 Relational database credentials:

The MfCore library has the `Credentials` class, that holds the Relational Database Credentials.
The constructor receives a connection string, an user name and a password of the connection:

```java
// Create a RdbCredentials
Credentials cred = new Credentials("jdbc:postgresql://localhost/airport3", "admin", "admin");
```

### 2.2 MongoDB database credentials:

The MongoDB's credentials is defined with the class `MongoConnectionCredentials`, requiring the `host`, `port`, `database name`, `user name` and `password`, in this order to be constructed

```java
// Create a MongoDB credentials object
MongoConnectionCredentials mongoCredentials = new MongoConnectionCredentials("localhost", 27017, "test", null, null);
```

### 2.3 Configuring the Migration Specifications:

Now it's time to customize the migration using the `MigrationSpec` class:

```java
MigrationSpec migrationSpec = MigrationSpec.builder()
        .name("my first migration using MFCore")    // Name (can be repeated)
        .LLM("gpt-4o-mini")                         // GPT model to be used on LLM requests (needs to match OpenAi's API reference)
        .prioritize_performance(true)               // Prefer performance instead of consistency
        .allow_ref(true)                            // Allow to use references on MongoDB documents
        .framework(Framework.SPRING_DATA)           // Desired ONM
        .workload(List.of(                          // List of workload to create an optimized schema
                new MigrationSpec.Workload(50, "SELECT * FROM clients"),
                new MigrationSpec.Workload(50, "SELECT * FROM products")
        ))
        .build();
```

## 3. Create a Binder:

As explained [here](Components#injected-and-export-fields), some Steps needs an extra way to communicate between them, besides the standard "input/output" method in the pipeline pattern.

For that, we need to create a Binder that will holds all this objects required by multiples objects:

```java
IMfBinder binder  = new MfMigrator.Binder();
```

### 3.1 Bind the MongoDB credential:

Now we can add that `MongoConnectionCredentials` which were created early:
To achieve that, we use the `bind` method, passing the identifier (using the `DefaultInjectParams` enum) and the `MongoConnectionCredentials` object.

```java
binder.bind(DefaultInjectParams.MONGO_CREDENTIALS.getValue(), mongoCredentials);
```

### 3.2 Bind the LLM's API Key:

In order to use LLM's API, the user needs to provide a API Key, and make available to all the steps using the Binder:

```java
binder.bind(DefaultInjectParams.LLM_KEY.getValue(), System.getenv("LLM_KEY"));
```

### 3.3 Bind the MigrationSpecs:

Now we bind the MigrationSpecs as well:

```java
binder.bind(DefaultInjectParams.MIGRATION_SPEC.getValue(), migrationSpec);
```

> **ⓘ** To know all the DefaultInjectParams, check [here](Classes#defaultinjectparams)

## 4. Create Steps:

Each Step of the migration pipeline needs to be created separately.

### 4.1 Observers (Optional):

All the Steps supports observers, which are the way to communicate with them and act based on their current state. Let's see some usages example:

> Each step can holds any number of observers

> When the observer callback returns `true`, the pipeline is stopped. This is useful when critical error occurs

#### 4.1.1 Generic Observers:

This observers can be used by any Steps, because their implementation does not specifies any `TInput` or `TOutput` parameter:

```java
IMfStepObserver genericObserver = new IMfStepObserver<>() {
    @Override
    // Called when the Step starts
    public boolean OnStepStart(String s, Object o) {
        System.out.print("Step: " + s + "started with input: " + o);
        return false;
    }
    @Override
    // Called when the Steps ends
    public boolean OnStepEnd(String s, Object o) {
        System.out.print("Step: " + s + "ended with output: " + o);
        return true; // Make the pipeline stop and exit
    }
    @Override
    // Called when a critical error occurs
    public boolean OnStepCrash(String s, Throwable throwable) {
        System.out.print("Step: " + s + "crashed with Exception: " + throwable);
        return false;
    }
    @Override
    // Called when a non-critical error occurs
    public boolean OnStepError(String s, String s1) {
        System.out.print("Error in Step: " + s + ": " + s1);
        return false;
    }
};
```

#### 4.1.2 Specific Observer:

Specifying the `TInput` and `TOutput` makes the Observer works only on Steps that has this `TInput` and `TOutput` as well. This kind of observer is used then we need to use the provided input or output types.

Example: To create an observer that will work only with `GenerateJavaCodeStep`, we need to check in the [Steps table](Steps#steps) for what are the "Input type" and "Output type" and add as a type parameter:

```java
IMfStepObserver<Model, GeneratedJavaCode> generatedJavaCodeObserver = new IMfStepObserver<>() {
    @Override
    public boolean OnStepStart(String s, Model model) {
        return false;
    }
    @Override
    public boolean OnStepEnd(String s, GeneratedJavaCode generatedJavaCode) {
        System.out.print("Classes generated:");
        generatedJavaCode.getCode().keySet().forEach(System.out::println);
        return false;
    }
    @Override
    public boolean OnStepCrash(String s, Throwable throwable) {
        return false;
    }
    @Override
    public boolean OnStepError(String s, String s1) {
        return false;
    }
};
```

This way we can easily access the input and output parameters.

### 4.2 Creating the Steps:

We can easily create steps using the `MfMigrationStepFactory` class, creating a instance and calling the "create" methods of each step desired, and pass the observers for this step as parameters

> Each step can holds any number of observers

```java
MfMigrationStepFactory factory = new MfMigrationStepFactory();

IMfMigrationStep acquireMetadata = factory.createAcquireMetadataStep(); // No observer
IMfMigrationStep generateModel = factory.createGenerateModelStep(genericObserver); // Only one observer
IMfMigrationStep generateCode = factory.createGenerateJavaCodeStep(generatedJavaCodeObserver, genericObserver); // Two observers
IMfMigrationStep migrateStep = factory.createMigrateDatabaseStep(genericObserver);
IMfMigrationStep validateStep = factory.createValidatorStep(genericObserver);
```

## 5. Create the Migrator:

The migrator is responsible for coordinating the execution of the Steps, preparing steps to be executed and calling the binder.

### 5.1 Specifying the steps manually:

```java
MfMigrator migrator = new MfMigrator(binder, List.of(acquireMetadata, generateModel, generateCode, validateStep, migrateStep));
```

When the `MfMigrator` is created this way, the steps will be executed in the order as specified on the `List`

### 5.2 Using the factory:

You can use the factory to specify the steps:

```java
MfMigrator migrator = new MfMigrator(binder, factory);
```

When the `MfMigrator` is created this way, the steps will be executed in the order they **was created on the factory**

## 6. Start execution:

Now its finally time to execute our pipeline. To start the pipeline we need to provide de input parameter of the first step, and `MfMigrator` takes cake of the rest. The output of the last step is returned as an `Object`, so we need to cast to the type defined in the [steps table](Steps)

### 6.1 Execute sync:

```java
VerificationReport report = (VerificationReport) migrator.execute(rdbCredentials);
```

### 6.2 Execute async:

```java
TemplatedThread thread = migrator.executeAsync(rdbCredentials);
VerificationReport report = (VerificationReport) thread.await();
```
