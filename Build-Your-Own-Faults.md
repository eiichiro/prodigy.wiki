You can build and deploy your own faults according to the following instructions.

Basics
---
You need to build a JAR file which is including fault classes and fault declaration file with all dependent classes, and pass it to `push` command to deploy.

Let's make a simple Maven project with reference to https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html, and add `prodigy-core` dependency to `pom.xml` to compile fault classes like this.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  ...
  <dependencies>
    ...
    <dependency>
      <groupId>io.eiichiro.prodigy</groupId>
      <artifactId>prodigy-core</artifactId>
      <!-- The latest version might be higher. -->
      <version>0.0.1-SNAPSHOT</version>
      <scope>provided</scope>
    </dependency>
    ...
```

Also add `maven-assembly-plugin` plugin to package JAR file with all dependencies.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  ...
  <build>
    <plugins>
      <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-assembly-plugin</artifactId>
          <version>3.1.1</version>
          <configuration>
            <descriptorRefs>
              <descriptorRef>jar-with-dependencies</descriptorRef>
            </descriptorRefs>
          </configuration>
          <executions>
            <execution>
              <id>make-assembly</id>
              <phase>package</phase>
              <goals>
                <goal>single</goal>
              </goals>
            </execution>
          </executions>
      </plugin>
    </plugins>
    ...
```

This diagram describes the general structure of fault classes.

![](https://github.com/eiichiro/prodigy/wiki/images/fault.png)

First, every fault class must extend `io.eiichiro.prodigy.Fault`.

```java
package com.example.faults;

import io.eiichiro.prodigy.Fault;

public class AwesomeFault extends Fault {
  ...
```

You can provide a custom fault name for the class with `io.eiichiro.prodigy.Named` annotation to inject or monitor it.

```java
package com.example.faults;

import io.eiichiro.prodigy.Fault;
import io.eiichiro.prodigy.Named;

@Named("awesome")
public class AwesomeFault extends Fault {
  ...
```

If you don't provide a custom fault name, Prodigy assumes the simple name of the class as its fault name.

Fault class can take its own parameters for work. You need to declare fields and corresponding getter/setter methods according to JavaBeans Naming Conventions for taking parameters like this.

```java
package com.example.faults;

import io.eiichiro.prodigy.Fault;
import io.eiichiro.prodigy.Named;

@Named("awesome")
public class AwesomeFault extends Fault {

  private String param1;

  public String getParam1() {
      return param1;
  }

  public void setParam1(String param1) {
      this.param1 = param1;
  }

  private int param2;

  public int getParam2() {
      return param2;
  }

  public void setParam2(int property2) {
      this.param2 = param2;
  }

  ...
```

Validator
---
You can add a capability of parameter validation to fault classes by implementing `io.eiichiro.prodigy.Validator`.

```java
package com.example.faults;

import io.eiichiro.prodigy.Fault;
import io.eiichiro.prodigy.Named;
import io.eiichiro.prodigy.Validator;
import io.eiichiro.prodigy.Violation;

@Named("awesome")
public class AwesomeFault extends Fault implements Validator {
  ...
```

And validate parameters in `validate()` method. If any parameter is invalid, you need to add a new `io.eiichiro.prodigy.Violation` object to the return value with the error message.

```java
package com.example.faults;

import io.eiichiro.prodigy.Fault;
import io.eiichiro.prodigy.Named;
import io.eiichiro.prodigy.Validator;
import io.eiichiro.prodigy.Violation;

@Named("awesome")
public class AwesomeFault extends Fault implements Validator {
  ...

  @Override
  public Set<Violation> validate() {
    Set<Violation> violations = new HashSet<>();
    // Validation here
    return violations;
  }

  ...
```

When a fault name and parameters are sent from `inject` command, Prodigy creates a new fault instance corresponding to the specified name and binds the parameters to it. If the fault class to be instantiated implements `Validator` interface, Prodigy invokes `validate()` method on the instance to check if the specified parameters are valid. Prodigy schedules a new fault entry only if the return value is an empty set of `Violation`.

If you want to access to some AWS resources for the validation, you can modify the managed IAM policy named `prodigy-<YOUR_PROFILE>-validator-<YOUR_REGION>` and add additional permissions.

Controller
---
There are two types of simulating failures in Prodigy. The first one is Controller type, which controls some resources externally to simulate failures like changing route table settings or shutting down virtual machines randomly.

You can add a capability of controlling resources to fault classes by implementing `io.eiichiro.prodigy.Controller`.

```java
package com.example.faults;

import io.eiichiro.prodigy.Controller;
import io.eiichiro.prodigy.Fault;
import io.eiichiro.prodigy.Named;
import io.eiichiro.prodigy.Validator;
import io.eiichiro.prodigy.Violation;

@Named("awesome")
public class AwesomeFault extends Fault implements Validator, Controller {
  ...
```

And control resources to activate a failure in `activate()` method and deactivate a failure in `deactivate()` method.

```java
package com.example.faults;

import io.eiichiro.prodigy.Controller;
import io.eiichiro.prodigy.Fault;
import io.eiichiro.prodigy.Named;
import io.eiichiro.prodigy.Validator;
import io.eiichiro.prodigy.Violation;

@Named("awesome")
public class AwesomeFault extends Fault implements Validator, Controller {
  ...

  @Override
  public void activate() {
    // Changing resources for failure activation here
  }

  @Override
  public void deactivate() {
    // Reverting back the change for failure deactivation here
  }

  ...
```

Once a fault entry is scheduled by `inject` command, Prodigy constructs a new fault instance with the name and parameters and invokes `activate()` method if the fault class implements `Controller` interface. Also a fault entry is unscheduled by `eject` command, Prodigy constructs a new fault instance with the name and parameters again and invokes `deactivate()` method. If these methods throw an exception, Prodigy invokes them again infinitely.

If you want to access to some AWS resources for the validation, you can modify the managed IAM policy named `prodigy-<YOUR_PROFILE>-controller-<YOUR_REGION>` and add additional permissions.

Interceptor
---
The second type of simulating failures in Prodigy is Interceptor, which intercepts invocations of some resources and manipulates them in an application to simulate failures like returning specific HTTP errors or delaying responses in some serverless services.

You can add a capability of intercepting resource invocations to fault classes by implementing `io.eiichiro.prodigy.Interceptor`.

```java
package com.example.faults;

import io.eiichiro.prodigy.Controller;
import io.eiichiro.prodigy.Fault;
import io.eiichiro.prodigy.Interceptor;
import io.eiichiro.prodigy.Invocation;
import io.eiichiro.prodigy.Named;
import io.eiichiro.prodigy.Validator;
import io.eiichiro.prodigy.Violation;

@Named("awesome")
public class AwesomeFault extends Fault implements
    Validator, Controller, Interceptor {
  ...
```

And manipulate invocations to apply the fault in `apply()` method. `io.eiichiro.prodigy.Invocation` object represents every method invocation stuff like object and method invoked, arguments, the invocation result and an exception to be thrown. You can make sure the invocation is the target to intercept with the object and method in the passed `Invocation` and manipulate the arguments, the invocation result and an exception to be thrown with/without the original invocation. If you want to let the original invocation proceed, call `proceed()` method on the `Invocation` object. If you return `true` as the return value, Prodigy gets back the invocation result to the client immediately, and if you return `false`, Prodigy continues to invoke `apply()` method on other active interceptors if there are.

```java
package com.example.faults;

import io.eiichiro.prodigy.Controller;
import io.eiichiro.prodigy.Fault;
import io.eiichiro.prodigy.Interceptor;
import io.eiichiro.prodigy.Invocation;
import io.eiichiro.prodigy.Named;
import io.eiichiro.prodigy.Validator;
import io.eiichiro.prodigy.Violation;

@Named("awesome")
public class AwesomeFault extends Fault implements
    Validator, Controller, Interceptor {
  ...

  @Override
  public boolean apply(Invocation invocation) throws Throwable {
    // Checking if the invocation is the target to intercept here
    // Manipulating the invocation here
    return true;  // if the fault has been applied and gets back to the client
  }

  ...
```

If `proceed()` method is invoked twice in the same `Invocation`, Prodigy throws an exception and gets back to the client immediately. If all interceptors return `false` and `proceed()` method has never invoked on the `Invocation`, Prodigy invokes `proceed()` method and gets back to the client. If an exception to be thrown is set on the `Invocation` after the interception, Prodigy re-throws it to the client. Otherwise, Prodigy returns the result object on the `Invocation` to the client.

You can apply Interceptor faults to some client objects in your application with `io.eiichiro.prodigy.Prodigy` helper class. Pass the client object to be intercepted to `adapt()` method on the class.

```java
package com.example.app;

import io.eiichiro.prodigy.Prodigy;

public class YourApp {
  ...

  private SomeClient client = Prodigy.adapt(buildSomeClient());

  public void doSomething() {
    ...
    client.hello();   // Interceptors applied
    ...
```

Client object passed to `adapt()` must be an interface type. If you pass the object as a class type, Prodigy throws an exception.

Also you need to add the managed IAM policy named `prodigy-<YOUR_PROFILE>-<YOUR_REGION>` to the IAM role or IAM user for your application to have access to Prodigy resources.

Fault Declaration File
---
Finally you need to create fault declaration file named `prodigy.faults` to be located in the root of JAR file to be deployed.

Save the file in `${basedir}/src/main/resources` directory in your Maven project like this.

```
your-faults
|-- pom.xml
`-- src
    |-- main
    |   |-- java
    |   |   `-- com
    |   |       `-- example
    |   |           `-- faults
    |   |               `-- AwesomeFault.java
    |   `-- resources
    |       `-- prodigy.faults
```

And declare the fully qualified name of the fault classes to be added to the Prodigy deployment in the file.

```
# Comment here
com.example.faults.AwesomeFault
```

Prodigy skips reading the lines start with `#` and ignores to load classes that do not extend `io.eiichiro.prodigy.Fault` or not found in the classpath.

Type the following command at the project root directory to package JAR file with all dependencies.

```
$ mvn package
```

You will find a JAR file the name ends with `jar-with-dependencies.jar`. Now you can pass it to `push` command to deploy.
