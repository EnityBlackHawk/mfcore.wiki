## Usage
**1. Configure inputs**
```java
// Create a MongoDB credentials object
MongoConnectionCredentials mongoCredentials = new MongoConnectionCredentials("localhost", 27017, "test", null, null);

// Create a RdbCredentials
var cred = new RdbCredentials("jdbc:postgresql://localhost/airport3", "admin", "admin");

// Bind the an GPT key into the pipeline
IMfBinder binder = new MfMigrator.Binder()
                .bind(DefaultInjectParams.LLM_KEY, System.getenv("LLM_KEY"));
```

**2. Create steps**
```java
// Create the Factory
MfMigrationStepFactory mfMigrationStepFactory = new MfMigrationStepFactory();

// Instanciate each step of the migration
IMfMigrationStep acquireMetadataStep = mfMigrationStepFactory.createAcquireMetadataStep();
IMfMigrationStep generateModelStep = mfMigrationStepFactory.createGenerateModelStep(migrationSpec);
IMfMigrationStep generateJavaCodeStep = mfMigrationStepFactory.createGenerateJavaCodeStep();
IMfMigrationStep migrateDatabaseStep = mfMigrationStepFactory.createMigrateDatabaseStep(credentials);
IMfMigrationStep validatorStep = mfMigrationStepFactory.createValidatorStep();
```

**3. Create and run migrator**
```java
// Create the migrator
MfMigrator mfMigrator = new MfMigrator(
                            binder, 
                            List.of(
                                acquireMetadataStep, 
                                generateModelStep, 
                                generateJavaCodeStep, 
                                migrateDatabaseStep, 
                                validatorStep
                            )
);

// Start the pipeline passing the first Step parameter.
VerificationReport rep = (VerificationReport) mfMigrator.execute(cred);
```