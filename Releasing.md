## Release TeamApps
```bash
# check if build works
mvn clean install

# execute release plugin
mvn -P javadoc-jar,sources-jar,license-handling,release release:prepare
mvn release:perform # might take a while!

# If all went right, the artifacts should be deployed on sonatypes "staging" repository.
# check https://oss.sonatype.org/

# If everything looks good, move from "staging" to "release" repository.
cd target/checkout
mvn nexus-staging:release

# check https://oss.sonatype.org/
```

## Release TeamApps - short version
```bash
mvn -P javadoc-jar,sources-jar,license-handling,release release:prepare release:perform && cd target/checkout && mvn nexus-staging:release
```

## Trouble Shooting

* Check https://status.maven.org/