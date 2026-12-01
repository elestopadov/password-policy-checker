# Password Policy Checker

Educational Java project demonstrating Maven, JUnit, Javadoc, Checkstyle and executable JAR creation.

## Requirements

- JDK 21
- Apache Maven 3.9+


## Project structure

```text
password-policy-checker/
.
├── config
│   └── checkstyle
│       └── checkstyle.xml
├── LICENSE
├── MANIFEST.MF
├── pom.xml
├── README.md
└── src
    ├── main
    │   └── java
    │       └── com
    │           └── example
    │               └── policy
    │                   ├── Main.java
    │                   ├── package-info.java
    │                   ├── PasswordPolicy.java
    │                   ├── PasswordValidator.java
    │                   └── ValidationResult.java
    └── test
        └── java
            └── com
                └── example
                    └── policy
                        ├── PasswordPolicyTest.java
                        ├── PasswordValidatorTest.java
                        └── ValidationResultTest.java

```

## Password policy

The default application policy requires:

- minimum length: 8 Unicode code points;
- maximum length: 64 Unicode code points;
- at least one uppercase letter;
- at least one lowercase letter;
- at least one digit;
- at least one special character from `!@#$%^&*()-_=+[]{};:,.?/`.

## Build

```bash
mvn clean package
```

The resulting JAR is created in `target/password-policy-checker-1.0.0.jar`.

## Run

```bash
java -jar target/password-policy-checker-1.0.0.jar "StrongPass1!"
```

Expected output:

```text
Password is valid.
```

Invalid example:

```bash
java -jar target/password-policy-checker-1.0.0.jar "weak"
```

## Tests

Run the 24 unit tests:

```bash
mvn test
```

Surefire writes XML reports to `target/surefire-reports/`.

## Javadoc

```bash
mvn javadoc:javadoc
```

Generated documentation is placed in `target/site/apidocs/`.

## Checkstyle

Checkstyle is executed separately from the Maven default lifecycle.

Run the analysis:

```bash
mvn checkstyle:checkstyle
```

Rules are stored in `config/checkstyle/checkstyle.xml`. The project contains intentional naming violations in `Main.java` for demonstration purposes.

The XML report is generated at `target/checkstyle-result.xml` and can be processed by Jenkins Warnings Next Generation.

To fail the build when violations are found, use:

```bash
mvn checkstyle:check
```

## Build results

Typical generated files include:

```text
target/
├── classes/
├── site/apidocs/
├── surefire-reports/
├── test-classes/
├── checkstyle-result.xml
└── password-policy-checker-1.0.0.jar
```

## Notes

`MANIFEST.MF` is kept in the repository for comparison with the earlier manual-JAR stage of the course. 
The Maven JAR Plugin generates the executable JAR manifest from the `mainClass` configured in `pom.xml`; the file is not copied into the JAR by a custom build step.
