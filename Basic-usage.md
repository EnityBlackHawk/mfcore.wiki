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
The MfCore library was the `Credentials` class, that holds the Relational Database Credentials.
The constructor receives a connection string, a user and a password of the connection:

```java
// Create a RdbCredentials
Credentials cred = new Credentials("jdbc:postgresql://localhost/airport3", "admin", "admin");
```

### 2.2 MongoDB database credentials:
The MongoDB's credentials is defined with the class `MongoConnectionCredentials`, requiring the `host`, `port`, `database name`, `user` and `password`

```java
// Create a MongoDB credentials object
MongoConnectionCredentials mongoCredentials = new MongoConnectionCredentials("localhost", 27017, "test", null, null);
```

## 3 Create a Binder:
As explained [here](Components.md#injected-and-export-fields), some Steps needs an extra way to communicate between then, besides the standard "input/output" method in the pipeline pattern.

For that, we need to create a Binder that will hold all this objects required by multiples objects:
```java
IMfBinder binder  = new MfMigrator.Binder();
```

### 3.1 Bind the MongoDB credential:
Now we can add that `MongoConnectionCredentials` which were created early:
To achieve that, we use the `bind` method, passing the identifier (using the `DefaultInjectParams` enum) and the  `MongoConnectionCredentials` object.

```java
binder.bind(DefaultInjectParams.MONGO_CREDENTIALS.getValue(), mongoCredentials);
```

### 3.2 Bind the LLM's API Key:
In order to use LLM's API, the user needs to provide a API Key, and make avaliable to all the steps using the Binder:


```java
binder.bind(DefaultInjectParams.LLM_KEY.getValue(), "API_KEY");
```

> **ⓘ** To know all the DefaultInjectParams, check [here](Classes.md#defaultinjectparams)

