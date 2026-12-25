# codbex-platform-parent
Parent Module for Platform Products

## Pom properties

| Property Name        | Description                     | Default Value |
|----------------------|---------------------------------|---------------|
| skipTests            | Skip unit tests (*.Test)        | false         |
| skipITs              | Skip integration tests  (*.IT)  | true          |
| skip.code.formatting | Skip java code formatting       | false         |
| maven.javadoc.skip   | Skip javadoc                    | false         |
| license.skip         | Skip license headers generation | false         |

## Profiles

| Profile Name      | Description                                                          |
|-------------------|----------------------------------------------------------------------|
| tests             | Run unit and integration tests                                       |
| unit-tests        | Run unit tests                                                       |
| integration-tests | Run integration tests                                                |
| quick-build       | Build project skipping tests, javadoc, licensing and code formatting |
| format            | Format the code                                                      |

To activate a profile, add it to the maven command.<br>Example:
```
mvn clean install -P quick-build
```

## Where it is published

Releases go to the [GitHub Packages](https://github.com/orgs/codbex/packages?repo_name=codbex-platform-parent) of this
repository. Versions up to 15.60.0 are also on Maven Central.

GitHub Packages asks for a token even for public packages. To build a product against a newer parent, add a
personal access token (classic) with the `read:packages` scope to `~/.m2/settings.xml`:

```xml
<servers>
    <server>
        <id>github</id>
        <username>YOUR_GITHUB_USER</username>
        <password>YOUR_TOKEN</password>
    </server>
</servers>
```

GitHub Actions workflows use their own `GITHUB_TOKEN`.
