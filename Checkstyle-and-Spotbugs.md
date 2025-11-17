# Checkstyle and SpotBugs
* https://checkstyle.org/
* https://spotbugs.github.io/

## Run Checkstyle
```
$mvnw checkstyle:check
```

Try to fix error and warning !!

## Run SpotBugs
```
$mvnw spotbugs:check
```

Try to fix error !!

## Add to git hooks
* pre-commit

```
#!/bin/sh

# Run and check error from SpotBugs
./mvnw spotbugs:check
if [ $? -ne 0 ]; then
  echo "SpotBugs found issues. Please fix them before committing."
  exit 1
fi
```